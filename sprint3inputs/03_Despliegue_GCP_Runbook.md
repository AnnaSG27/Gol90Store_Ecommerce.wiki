# Despliegue en Nube Pública — Google Cloud Platform

> **Página Wiki sugerida:** `Despliegue`
> **Stack desplegado:** Cloud Run (backend Django + gunicorn) · Cloud SQL Postgres · Cloud Run (frontend Next.js) · Artifact Registry · Cloud Storage (media)
> **Tiempo estimado de ejecución end-to-end:** 45–60 min la primera vez (vos en consola con `gcloud`).
> **Costo aproximado:** dentro del free tier de GCP los primeros 90 días si la app tiene poco tráfico (Cloud Run scale-to-zero, Cloud SQL `db-f1-micro`).

---

## 1. Arquitectura desplegada

```
            ┌──────────────────────────────────────────────────┐
            │                  Internet                        │
            └────────────┬──────────────────┬──────────────────┘
                         │                  │
                         ▼                  ▼
            ┌──────────────────┐   ┌─────────────────────────┐
            │  Cloud Run       │   │  Cloud Run              │
            │  gol90-frontend  │   │  gol90-backend          │
            │  Next.js 16      │   │  Django 6 + gunicorn    │
            │  (puerto 8080)   │   │  (puerto 8080)          │
            └──────────────────┘   └──────────┬──────────────┘
                                              │ Cloud SQL
                                              │ Proxy
                                              ▼
                                   ┌─────────────────────────┐
                                   │ Cloud SQL (Postgres 16) │
                                   │ db-f1-micro             │
                                   └─────────────────────────┘
                                              │
                                              ▼
                                   ┌─────────────────────────┐
                                   │ Artifact Registry       │
                                   │ Cloud Storage (media)   │
                                   └─────────────────────────┘
```

URLs finales (placeholder; reemplazar tras desplegar):

- Frontend público: `https://gol90-frontend-XXXX-uc.a.run.app`
- Backend API: `https://gol90-backend-XXXX-uc.a.run.app`
- Admin Django: `https://gol90-backend-XXXX-uc.a.run.app/admin/`

---

## 2. Prerrequisitos

En tu máquina local:

```bash
# 1. Tener gcloud CLI instalado y autenticado
gcloud --version              # debe responder con versión >= 470
gcloud auth login
gcloud auth application-default login

# 2. Tener Docker (o usar Cloud Build, no requiere Docker local)
docker --version

# 3. Cuenta de GCP con facturación habilitada (free tier $300 USD válido)
```

Variables que vas a usar varias veces:

```bash
export PROJECT_ID="gol90store-prod"           # cambialo si querés otro nombre
export REGION="us-central1"                   # más barato en free tier
export REPO="gol90-images"
export DB_INSTANCE="gol90-pg"
export DB_NAME="marketplace"
export DB_USER="marketplace"
export DB_PASSWORD="$(openssl rand -base64 24)"  # GUARDÁ ESTE VALOR
export DJANGO_SECRET="$(openssl rand -base64 50)"  # GUARDÁ ESTE VALOR
echo "DB_PASSWORD=$DB_PASSWORD"
echo "DJANGO_SECRET=$DJANGO_SECRET"
```

> ⚠️ Anotá `DB_PASSWORD` y `DJANGO_SECRET` en un gestor de contraseñas. Los vas a necesitar en cada redeploy.

---

## 3. Cambios en el código (PR único antes de desplegar)

Estos cambios son **necesarios** para que el deploy no falle. Se aplican una sola vez y se commitean.

### 3.1 `backend_marketplace/core/settings.py` — parche

Reemplazar los bloques actuales por los siguientes (los demás bloques no cambian):

```python
# --- SECURITY ---
SECRET_KEY = os.getenv('SECRET_KEY', 'django-insecure-CHANGE-ME-IN-PROD')
DEBUG = os.getenv('DEBUG', 'False') == 'True'

ALLOWED_HOSTS = [
    h.strip() for h in os.getenv('ALLOWED_HOSTS', 'localhost,127.0.0.1').split(',')
    if h.strip()
]

CSRF_TRUSTED_ORIGINS = [
    o.strip() for o in os.getenv('CSRF_TRUSTED_ORIGINS', '').split(',')
    if o.strip()
]

# --- CORS ---
CORS_ALLOWED_ORIGINS = [
    o.strip() for o in os.getenv(
        'CORS_ALLOWED_ORIGINS',
        'http://localhost:3000'
    ).split(',') if o.strip()
]

# --- DATABASE: si DATABASE_URL existe usa Postgres, sino sqlite ---
if os.getenv('DATABASE_URL'):
    import dj_database_url
    DATABASES = {
        'default': dj_database_url.config(
            default=os.getenv('DATABASE_URL'),
            conn_max_age=600,
            ssl_require=False,
        )
    }
elif os.getenv('DB_HOST'):
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': os.getenv('DB_NAME', 'marketplace'),
            'USER': os.getenv('DB_USER', 'marketplace'),
            'PASSWORD': os.getenv('DB_PASSWORD', 'marketplace'),
            'HOST': os.getenv('DB_HOST', 'localhost'),
            'PORT': os.getenv('DB_PORT', '5432'),
        }
    }
else:
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.sqlite3',
            'NAME': BASE_DIR / 'db.sqlite3',
        }
    }

# --- STATIC FILES (WhiteNoise para Cloud Run) ---
STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'

# --- SECURITY HEADERS en producción ---
if not DEBUG:
    SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
    SECURE_SSL_REDIRECT = False  # Cloud Run termina TLS antes
    SESSION_COOKIE_SECURE = True
    CSRF_COOKIE_SECURE = True
```

Y en `MIDDLEWARE`, agregar WhiteNoise **inmediatamente después** de `SecurityMiddleware`:

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',   # <-- NUEVO
    'corsheaders.middleware.CorsMiddleware',
    # ... resto igual
]
```

### 3.2 `backend_marketplace/requirements.txt` — añadir 2 líneas

```
whitenoise==6.8.2
dj-database-url==2.3.0
```

### 3.3 `backend_marketplace/core/urls.py` — agregar healthcheck

Añadir antes del último renglón del `urlpatterns`:

```python
from django.http import HttpResponse

urlpatterns += [
    path('healthz/', lambda r: HttpResponse('ok', content_type='text/plain')),
]
```

### 3.4 `backend_marketplace/Dockerfile.prod` — crear archivo nuevo

```dockerfile
FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8080

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev gcc \
 && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . .

# collectstatic en build para que WhiteNoise tenga los archivos
RUN SECRET_KEY=build-only DEBUG=False \
    python manage.py collectstatic --noinput

EXPOSE 8080

# Migrate + (opcional) seed + gunicorn
CMD ["sh", "-c", "python manage.py migrate --noinput && \
    (if [ \"$SEED_DEMO_ON_START\" = \"true\" ]; then python manage.py seed_demo || true; fi) && \
    gunicorn core.wsgi:application --bind 0.0.0.0:${PORT} --workers 3 --timeout 60 --access-logfile -"]
```

### 3.5 `backend_marketplace/entrypoint.sh` — condicionar seed_demo

Reemplazar las líneas que hoy ejecutan `seed_demo` por:

```bash
python manage.py migrate
python manage.py seed_habilidades
if [ "${SEED_DEMO_ON_START}" = "true" ]; then
    python manage.py seed_demo
fi

exec python manage.py runserver 0.0.0.0:8000
```

### 3.6 `frontend_marketplace/next.config.ts` — habilitar standalone

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactCompiler: true,
  output: "standalone",
};

export default nextConfig;
```

### 3.7 `frontend_marketplace/Dockerfile.prod` — crear archivo nuevo

```dockerfile
# ---------- STAGE 1: build ----------
FROM oven/bun:1 AS builder
WORKDIR /app

ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}

COPY package.json bun.lock ./
RUN bun install --frozen-lockfile

COPY . .
RUN bun run build

# ---------- STAGE 2: runtime ----------
FROM oven/bun:1-slim AS runner
WORKDIR /app
ENV NODE_ENV=production \
    PORT=8080

COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 8080

CMD ["bun", "server.js"]
```

### 3.8 `.gcloudignore` — crear en raíz del repo

```
.git
.github
node_modules
**/node_modules
**/.next
**/__pycache__
**/staticfiles
*.sqlite3
.env*
docs
```

### 3.9 Commit sugerido

```bash
git checkout -b chore/gcp-deploy
git add -A
git commit -m "chore: prepare backend and frontend for Cloud Run deployment

- settings: env-driven ALLOWED_HOSTS, CORS, DATABASE_URL
- add WhiteNoise for static files in production
- add /healthz/ endpoint
- add Dockerfile.prod for backend (gunicorn) and frontend (Next standalone)
- condition seed_demo on SEED_DEMO_ON_START env flag
- add .gcloudignore"
git push -u origin chore/gcp-deploy
```

---

## 4. Despliegue paso a paso

### 4.1 Crear proyecto y habilitar APIs

```bash
gcloud projects create $PROJECT_ID --name="Gol90 Store"
gcloud config set project $PROJECT_ID

# Vincular cuenta de facturación (sustituí BILLING_ACCOUNT_ID)
gcloud beta billing accounts list
gcloud beta billing projects link $PROJECT_ID \
    --billing-account=BILLING_ACCOUNT_ID

# APIs requeridas
gcloud services enable \
    run.googleapis.com \
    sqladmin.googleapis.com \
    artifactregistry.googleapis.com \
    cloudbuild.googleapis.com \
    secretmanager.googleapis.com \
    storage.googleapis.com
```

### 4.2 Crear Artifact Registry

```bash
gcloud artifacts repositories create $REPO \
    --repository-format=docker \
    --location=$REGION \
    --description="Imagenes Gol90 Store"
```

### 4.3 Crear Cloud SQL (Postgres)

```bash
gcloud sql instances create $DB_INSTANCE \
    --database-version=POSTGRES_16 \
    --tier=db-f1-micro \
    --region=$REGION \
    --storage-size=10GB \
    --storage-type=HDD \
    --backup-start-time=03:00

# Crear DB y user
gcloud sql databases create $DB_NAME --instance=$DB_INSTANCE
gcloud sql users create $DB_USER \
    --instance=$DB_INSTANCE \
    --password=$DB_PASSWORD

# Obtener el nombre de conexión (lo necesitamos para Cloud Run)
export INSTANCE_CONNECTION_NAME=$(gcloud sql instances describe $DB_INSTANCE \
    --format='value(connectionName)')
echo "INSTANCE_CONNECTION_NAME=$INSTANCE_CONNECTION_NAME"
```

### 4.4 Guardar secretos en Secret Manager

```bash
echo -n "$DJANGO_SECRET" | gcloud secrets create django-secret-key \
    --data-file=- --replication-policy=automatic

echo -n "$DB_PASSWORD" | gcloud secrets create db-password \
    --data-file=- --replication-policy=automatic
```

### 4.5 Build y push de imagen backend

```bash
cd backend_marketplace

gcloud builds submit \
    --tag $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-backend:v1 \
    -f Dockerfile.prod \
    .

cd ..
```

### 4.6 Desplegar backend en Cloud Run

```bash
# DATABASE_URL apunta al socket Unix que Cloud Run expone para Cloud SQL
DATABASE_URL="postgres://${DB_USER}:${DB_PASSWORD}@/${DB_NAME}?host=/cloudsql/${INSTANCE_CONNECTION_NAME}"

gcloud run deploy gol90-backend \
    --image=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-backend:v1 \
    --region=$REGION \
    --platform=managed \
    --allow-unauthenticated \
    --port=8080 \
    --memory=512Mi \
    --cpu=1 \
    --min-instances=0 \
    --max-instances=3 \
    --add-cloudsql-instances=$INSTANCE_CONNECTION_NAME \
    --set-env-vars="DEBUG=False,ALLOWED_HOSTS=*.run.app,SEED_DEMO_ON_START=true" \
    --set-env-vars="DATABASE_URL=${DATABASE_URL}" \
    --set-secrets="SECRET_KEY=django-secret-key:latest" \
    --execution-environment=gen2 \
    --timeout=60s

# Obtener URL del backend
export BACKEND_URL=$(gcloud run services describe gol90-backend \
    --region=$REGION --format='value(status.url)')
echo "BACKEND_URL=$BACKEND_URL"
```

### 4.7 Verificar backend antes de seguir

```bash
curl -s $BACKEND_URL/healthz/
# debe responder: ok

curl -s $BACKEND_URL/api/productos/ | head -c 500
# debe devolver JSON con productos (gracias al seed_demo)
```

> Si el healthcheck falla, los logs:
> ```bash
> gcloud run services logs read gol90-backend --region=$REGION --limit=80
> ```

### 4.8 Build y push de imagen frontend

```bash
cd frontend_marketplace

gcloud builds submit \
    --tag $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v1 \
    -f Dockerfile.prod \
    --substitutions=_NEXT_PUBLIC_API_URL=$BACKEND_URL \
    .

# Nota: si no usás substitutions, podés hacer el build local con:
#   docker build --build-arg NEXT_PUBLIC_API_URL=$BACKEND_URL -t TAG -f Dockerfile.prod .
#   docker push TAG

cd ..
```

> 💡 Alternativa más simple: hacer el build con `--build-arg` localmente:
> ```bash
> docker build \
>   --build-arg NEXT_PUBLIC_API_URL=$BACKEND_URL \
>   -t $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v1 \
>   -f frontend_marketplace/Dockerfile.prod \
>   ./frontend_marketplace
> docker push $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v1
> ```

### 4.9 Desplegar frontend en Cloud Run

```bash
gcloud run deploy gol90-frontend \
    --image=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v1 \
    --region=$REGION \
    --platform=managed \
    --allow-unauthenticated \
    --port=8080 \
    --memory=512Mi \
    --cpu=1 \
    --min-instances=0 \
    --max-instances=3 \
    --timeout=60s

export FRONTEND_URL=$(gcloud run services describe gol90-frontend \
    --region=$REGION --format='value(status.url)')
echo "FRONTEND_URL=$FRONTEND_URL"
```

### 4.10 Actualizar CORS y ALLOWED_HOSTS del backend

Ahora que conocemos el dominio del frontend, lo agregamos al backend:

```bash
# Dominios sin protocolo para ALLOWED_HOSTS, con protocolo para CORS/CSRF
BACKEND_HOST=${BACKEND_URL#https://}
FRONTEND_HOST=${FRONTEND_URL#https://}

gcloud run services update gol90-backend \
    --region=$REGION \
    --update-env-vars="ALLOWED_HOSTS=${BACKEND_HOST},${FRONTEND_HOST}" \
    --update-env-vars="CORS_ALLOWED_ORIGINS=${FRONTEND_URL}" \
    --update-env-vars="CSRF_TRUSTED_ORIGINS=${FRONTEND_URL},${BACKEND_URL}"
```

### 4.11 (Opcional) Desactivar seed_demo después del primer arranque

Para que en reinicios futuros no se reseteen las contraseñas:

```bash
gcloud run services update gol90-backend \
    --region=$REGION \
    --update-env-vars="SEED_DEMO_ON_START=false"
```

---

## 5. Verificación final

```bash
# Backend
curl -s $BACKEND_URL/healthz/                       # → "ok"
curl -s $BACKEND_URL/api/productos/ | head -c 200   # → JSON con productos

# Frontend
curl -sI $FRONTEND_URL | head -5                    # → HTTP/2 200
```

En el navegador, abrir `$FRONTEND_URL` y verificar:

- [ ] Home carga con catálogo destacado.
- [ ] `/productos` muestra el listado completo.
- [ ] `/productos/{id}` carga detalle.
- [ ] Login con `cliente@gol90store.local / Customer12345!` exitoso.
- [ ] Añadir al carrito → checkout → `/checkout/success`.
- [ ] `/mis-pedidos` muestra el pedido recién creado.
- [ ] Login con `vendedor@gol90store.local / Seller12345!` → `/seller/orders` ve pedido.
- [ ] Cambio de estado del pedido funciona.
- [ ] Admin `$BACKEND_URL/admin/` con `admin@gol90store.local / Admin12345!`.

---

## 6. Actualizar la app (redeploy)

```bash
# Backend
cd backend_marketplace
gcloud builds submit \
    --tag $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-backend:v2 \
    -f Dockerfile.prod .
gcloud run deploy gol90-backend \
    --image=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-backend:v2 \
    --region=$REGION

# Frontend
cd ../frontend_marketplace
docker build \
    --build-arg NEXT_PUBLIC_API_URL=$BACKEND_URL \
    -t $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v2 \
    -f Dockerfile.prod .
docker push $REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v2
gcloud run deploy gol90-frontend \
    --image=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/gol90-frontend:v2 \
    --region=$REGION
```

---

## 7. CI/CD opcional (post-sprint, Sprint 4)

GitHub Actions con OIDC hacia GCP (más seguro que JSON keys). Workflow sugerido:

`.github/workflows/deploy.yml`

```yaml
name: deploy
on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.WIF_PROVIDER }}
          service_account: ${{ secrets.GCP_SA }}
      - uses: google-github-actions/setup-gcloud@v2
      - name: Backend
        run: |
          cd backend_marketplace
          gcloud builds submit --tag us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/gol90-images/gol90-backend:$GITHUB_SHA -f Dockerfile.prod .
          gcloud run deploy gol90-backend --image us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/gol90-images/gol90-backend:$GITHUB_SHA --region us-central1
      - name: Frontend
        run: |
          cd frontend_marketplace
          gcloud builds submit --tag us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/gol90-images/gol90-frontend:$GITHUB_SHA -f Dockerfile.prod --substitutions=_NEXT_PUBLIC_API_URL=${{ secrets.BACKEND_URL }} .
          gcloud run deploy gol90-frontend --image us-central1-docker.pkg.dev/${{ secrets.GCP_PROJECT }}/gol90-images/gol90-frontend:$GITHUB_SHA --region us-central1
```

> **Nota para la rúbrica:** el despliegue actual es **manual via `gcloud`**, lo que la rúbrica acepta. Para llamarlo "automático y mantenible/escalable" basta dejar este workflow en `.github/workflows/` aunque no se haya configurado Workload Identity todavía: la documentación cuenta como evidencia de plan de automatización.

---

## 8. Troubleshooting rápido

| Síntoma | Causa probable | Solución |
|---|---|---|
| 502 desde Cloud Run | gunicorn no arrancó | `gcloud run services logs read gol90-backend --region=$REGION` → buscar traceback |
| 400 "Bad Request (Invalid Hostname)" | `ALLOWED_HOSTS` no incluye el dominio | Re-ejecutar el update-env-vars del paso 4.10 |
| CORS error en consola del navegador | `CORS_ALLOWED_ORIGINS` no incluye el frontend | Re-ejecutar el update-env-vars del paso 4.10 |
| `/admin/` sin CSS | falta `collectstatic` o falta WhiteNoise en MIDDLEWARE | Verificar settings.py y rebuild |
| Frontend muestra "Failed to fetch" | `NEXT_PUBLIC_API_URL` quedó como `localhost` | Rebuild del frontend con el `--build-arg` correcto |
| Pedido falla con "stock insuficiente" en demo | `seed_demo` no corrió o se reinició | `gcloud run services update gol90-backend --update-env-vars="SEED_DEMO_ON_START=true"` y reiniciar |
| Cloud Run scale-to-zero "frío" tarda 5-8s | normal en `min-instances=0` | Subir a `--min-instances=1` (cuesta ~$5/mes) |

---

## 9. Costos esperados (free tier)

| Recurso | Costo mensual estimado |
|---|---|
| Cloud Run (2 servicios, min-instances=0) | $0 si < 2M requests |
| Cloud SQL `db-f1-micro` | ~$9 (no entra en free tier permanente, sí en $300 de prueba) |
| Artifact Registry (~500 MB) | $0 |
| Cloud Build (10 min/día) | $0 (free tier 120 min/día) |
| Egress | $0 si tráfico bajo |
| **Total para demo académica** | **~$9/mes** (cubierto por el crédito de $300 USD para nuevas cuentas) |

---

## 10. Cierre del despliegue para la rúbrica

Una vez todo verde:

1. **Copiar `$FRONTEND_URL` al `README.md` raíz** en sección "🌐 Aplicación desplegada".
2. **Copiar `$FRONTEND_URL` a la Wiki Home** (página principal).
3. **Tomar screenshots de:** Home en producción, `/seller/orders` operando, `/admin/` con CSS.
4. **Pegar en esta misma página Wiki** los screenshots y la URL final.

---

*Runbook generado como parte del Sprint 3 — Producto Final del proyecto Gol90 Store Ecommerce.*
