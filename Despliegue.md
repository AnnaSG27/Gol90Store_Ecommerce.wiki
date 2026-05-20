# Despliegue en VM — Google Compute Engine

> **Sprint:** 3 (Producto Final)
> **Infraestructura:** 1 VM `e2-small` en GCE con Docker Compose (3 contenedores)
> **Tiempo estimado:** 30–45 min la primera vez.

---

## 1. Arquitectura desplegada

```
                        Internet
                            │
              ┌─────────────┴──────────────┐
              │   VM GCE — IP fija pública  │
              │                             │
              │  ┌─────────────────────┐    │
              │  │ frontend :3000      │    │  ← usuarios acceden aquí
              │  │ Next.js standalone  │    │
              │  └──────────┬──────────┘    │
              │             │               │
              │  ┌──────────▼──────────┐    │
              │  │ backend  :8000      │    │  ← API Django + gunicorn
              │  │ Django 6 + DRF      │    │
              │  └──────────┬──────────┘    │
              │             │ red interna   │
              │  ┌──────────▼──────────┐    │
              │  │ db (sin puerto)     │    │
              │  │ Postgres 16-alpine  │    │
              │  └─────────────────────┘    │
              └─────────────────────────────┘
```

- El frontend llama al backend vía `NEXT_PUBLIC_API_URL=http://<IP_DE_LA_VM>:8000`.
- La DB no expone ningún puerto al host (solo accesible dentro de la red Docker).
- Sin Nginx ni HTTPS en Sprint 3 — mejora planificada para Sprint 4.

---

## 2. Prerrequisitos

- Cuenta GCP con facturación habilitada (crédito $300 USD para nuevas cuentas).
- `gcloud` CLI instalado y autenticado (`gcloud auth login`).
- SSH key configurada en el proyecto GCP.

---

## 3. Pasos de despliegue

### 3.1 Crear la VM

```bash
gcloud compute instances create gol90-vm \
    --machine-type=e2-small \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --zone=us-central1-a \
    --tags=http-server,https-server \
    --boot-disk-size=20GB
```

### 3.2 Asignar IP estática

```bash
# Crear IP estática
gcloud compute addresses create gol90-ip --region=us-central1

# Obtener la IP asignada
gcloud compute addresses describe gol90-ip --region=us-central1 --format='value(address)'
# Anotá este valor — es tu <IP_DE_LA_VM>

# Asociar la IP a la instancia
gcloud compute instances delete-access-config gol90-vm \
    --access-config-name="External NAT" --zone=us-central1-a
gcloud compute instances add-access-config gol90-vm \
    --access-config-name="External NAT" \
    --address=$(gcloud compute addresses describe gol90-ip --region=us-central1 --format='value(address)') \
    --zone=us-central1-a
```

### 3.3 Reglas de firewall

```bash
# Puerto frontend
gcloud compute firewall-rules create allow-gol90-frontend \
    --allow=tcp:3000 \
    --target-tags=http-server \
    --description="Gol90 frontend Next.js"

# Puerto backend API
gcloud compute firewall-rules create allow-gol90-backend \
    --allow=tcp:8000 \
    --target-tags=http-server \
    --description="Gol90 backend Django"
```

### 3.4 Instalar Docker en la VM

```bash
gcloud compute ssh gol90-vm --zone=us-central1-a

# Dentro de la VM:
sudo apt-get update && sudo apt-get install -y docker.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker
```

### 3.5 Clonar el repositorio

```bash
# Dentro de la VM:
git clone https://github.com/AnnaSG27/Gol90Store_Ecommerce.git
cd Gol90Store_Ecommerce
git checkout main   # o la rama mergeada tras el PR
```

### 3.6 Configurar variables de entorno

```bash
# Dentro de la VM, dentro de Gol90Store_Ecommerce/:
cp .env.prod.example .env.prod
nano .env.prod
```

Reemplazá en el archivo:
- `IP_DE_LA_VM` → la IP del paso 3.2 (ej. `34.123.45.67`).
- `SECRET_KEY` → generá uno con `openssl rand -base64 50`.
- `DB_PASSWORD` y `POSTGRES_PASSWORD` → una contraseña fuerte (misma en ambos).

Ejemplo de `.env.prod` completo:
```
SECRET_KEY=<salida de openssl rand -base64 50>
DEBUG=False
ALLOWED_HOSTS=34.123.45.67,localhost
CORS_ALLOWED_ORIGINS=http://34.123.45.67:3000
CSRF_TRUSTED_ORIGINS=http://34.123.45.67:3000,http://34.123.45.67:8000
SEED_DEMO_ON_START=true
DB_HOST=db
DB_PORT=5432
DB_NAME=marketplace
DB_USER=marketplace
DB_PASSWORD=<contraseña-fuerte>
POSTGRES_DB=marketplace
POSTGRES_USER=marketplace
POSTGRES_PASSWORD=<contraseña-fuerte>
NEXT_PUBLIC_API_URL=http://34.123.45.67:8000
```

### 3.7 Levantar los contenedores

```bash
# Dentro de la VM:
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

El primer build tarda ~5 min. Monitorear:

```bash
docker compose -f docker-compose.prod.yml logs -f
```

### 3.8 Verificación

```bash
# Backend healthcheck
curl http://localhost:8000/healthz/
# → ok

# Productos cargados
curl http://localhost:8000/api/productos/ | head -c 300

# Frontend responde
curl -sI http://localhost:3000 | head -5
# → HTTP/1.1 200
```

En el navegador, verificar:
- `http://<IP_DE_LA_VM>:3000` — Home de la tienda carga.
- Login con `cliente@gol90store.local / Customer12345!` → checkout exitoso.
- Login con `vendedor@gol90store.local / Seller12345!` → panel vendedor con badge.
- `http://<IP_DE_LA_VM>:8000/admin/` → Django Admin con CSS (WhiteNoise activo).

> 📸 [Captura: Home de Gol90 Store en producción — IP de la VM visible en la barra del navegador]

![Panel del vendedor — sesión Vendedor Demo en localhost:3000](evidence/sprint3/vendedor-perfil.png)
*Sesión del vendedor demo activa en el frontend — verificación del flujo de autenticación y acceso al panel.*

![Django Admin — panel en localhost:8000/admin/](evidence/sprint3/admin-panel.png)
*Panel Django Admin con CSS cargado (WhiteNoise activo) — modelos Usuarios, Productos, Pedidos visibles.*

### 3.9 Desactivar seed tras el primer arranque

Para que reinicios futuros no reseteen los datos demo:

```bash
# Editar .env.prod:
SEED_DEMO_ON_START=false

# Reiniciar solo el backend:
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d backend
```

---

## 4. Redeploy (actualización)

```bash
# Dentro de la VM:
git pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

---

## 5. Troubleshooting

| Síntoma | Causa probable | Solución |
|---|---|---|
| `502 Bad Gateway` o frontend no carga | backend no arrancó o healthcheck falló | `docker compose logs backend` → buscar traceback Python |
| `DisallowedHost` en logs del backend | IP no está en `ALLOWED_HOSTS` | Verificar `.env.prod`: `ALLOWED_HOSTS=<IP>,localhost` |
| CORS error en consola del navegador | `CORS_ALLOWED_ORIGINS` incorrecta | Verificar `.env.prod`: `CORS_ALLOWED_ORIGINS=http://<IP>:3000` |
| `/admin/` sin CSS | WhiteNoise no configurado o `collectstatic` no corrió | Verificar que el Dockerfile.prod ejecute `collectstatic` |
| Frontend muestra `Failed to fetch` | `NEXT_PUBLIC_API_URL` apunta a `localhost` | Rebuild: `--env-file .env.prod up -d --build frontend` |
| DB no arranca | Contraseña incorrecta o volumen corrupto | `docker compose logs db`; si el volumen está corrupto: `docker volume rm <proyecto>_pgdata_prod` (⚠️ borra datos) |

---

## 6. Costos estimados

| Recurso | Costo mensual estimado |
|---|---|
| VM `e2-small` (us-central1) | ~$13 USD |
| IP estática | ~$3 USD |
| Disco boot 20 GB | ~$0.80 USD |
| Egress (tráfico bajo) | ~$0 |
| **Total aproximado** | **~$17 USD/mes** |

> Cubierto por el crédito de $300 USD para cuentas nuevas de GCP (~17 meses de runway).

---

## 7. Limitaciones Sprint 3 y plan Sprint 4

| Limitación | Estado Sprint 3 | Plan Sprint 4 |
|---|---|---|
| Sin HTTPS | Acceso por HTTP directo | Nginx + Certbot Let's Encrypt en la VM |
| Sin reverse proxy | Puertos 3000/8000 directos | Nginx como proxy en puerto 80/443 |
| Sin CI/CD automático | Deploy manual con `git pull` | GitHub Actions con SSH deploy o Cloud Build |
| Sin monitoreo | Solo logs Docker | Cloud Monitoring o Uptime Checks |
| Pago simulado | `SIM-{uuid}` sin pasarela real | Integración Wompi o MercadoPago |

---

*Guía de despliegue Sprint 3 — Producto Final del proyecto Gol90 Store Ecommerce.*
*Equipo: Andres Velez Rendon, Anna Sanchez, David Curelop, Abraham.*
