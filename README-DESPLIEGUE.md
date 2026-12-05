# Guía de despliegue

**Arquitectura**

```
Navegador ─▶ Vercel (panel React) ──HTTPS──▶ api.tudominio.com ─┐
Blogs en GitHub Pages ─▶ beacon.js / collect ─▶ metricas.tudominio.com ─┤  Servidor AWS (EC2)
                                                                 │  ┌ Caddy (HTTPS)
                                                                 └─▶│ cms ─▶ postgres
                                                                    │  │ └▶ builder (privado) ─▶ volumen con los .zip
                                                                    │ metrics ─▶ mongo
```
Las tres APIs, PostgreSQL y MongoDB corren en **un solo servidor** con Docker Compose. El Builder no se expone a internet: solo el CMS lo alcanza. Los .zip se guardan en un volumen de Docker, así que no hace falta S3.

## 0. Antes de tocar AWS
1. **Dominio.** Necesitas dos nombres que apunten a la IP del servidor (`api.…` y `metricas.…`). Si no tienes dominio, DuckDNS (duckdns.org) da subdominios gratis, por ejemplo `katia-api.duckdns.org` y `katia-metricas.duckdns.org`. Caddy puede emitir HTTPS para ellos.
2. **Token de GitHub** fine-grained con *Contents: Read and write* sobre los repos del blog y la landing.
3. **Repos en GitHub.** Sube a GitHub los cambios de `cms-api`, `builder-api`, `metrics-api` y `cms-front` (los commits que te fui dando) para clonarlos en el servidor.

## 1. Crear el servidor en AWS
1. EC2 → *Launch instance* → **Ubuntu 24.04 LTS**.
2. Tipo: **t3.small (2 GB RAM) como mínimo**; la compilación de Astro necesita memoria. Con t3.micro (1 GB) suele fallar. Revisa el costo actual en la calculadora de AWS antes de elegir.
3. Disco: **20 GB** (gp3).
4. Crea o elige un *key pair* y guarda el `.pem`.
5. Security group, reglas de entrada: **22** (SSH, solo tu IP), **80** y **443** (cualquiera). Nada más: ni 5432, ni 27017, ni 8000–8002.
6. Asigna una **Elastic IP** a la instancia (para que la IP no cambie al reiniciar) y apunta a ella tus dos dominios (registros A).

## 2. Preparar el servidor
```bash
ssh -i tu-llave.pem ubuntu@IP_DEL_SERVIDOR
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker ubuntu && exit        # vuelve a entrar por SSH para que aplique
```
Si el servidor es de 2 GB, agrega memoria de intercambio (evita que Astro se quede sin RAM):
```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 3. Bajar el código y configurar
```bash
mkdir ~/app && cd ~/app
git clone https://github.com/TU_USUARIO/cms-api.git
git clone https://github.com/TU_USUARIO/builder-api.git
git clone https://github.com/TU_USUARIO/metrics-api.git
# la carpeta deploy/ (de este zip) va al lado:
#   scp -i tu-llave.pem -r deploy ubuntu@IP_DEL_SERVIDOR:~/app/      (o súbela a un repo y clónala)
cd deploy && cp .env.example .env && nano .env
```
Llena el `.env`. Para cada secreto: `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`. **No subas `.env` a GitHub.**

## 4. Archivos que debes agregar a tus repos
Están en `archivos-para-repos/` de este zip. Copia cada uno a la raíz de su repo, haz commit y súbelo a GitHub **antes** de clonar en el servidor:
- `cms-api/`: `Dockerfile` y `.dockerignore`
- `builder-api/`: `Dockerfile` y `.dockerignore`
- `metrics-api/`: `.dockerignore` (su `Dockerfile` ya existía)

Commit sugerido en cada repo: `chore: Dockerfile para despliegue`.

## 5. Arrancar
```bash
cd ~/app/deploy
docker compose up -d --build
docker compose ps                      # todos en running; cms y builder "healthy"
docker compose logs -f cms             # ver que corrieron las migraciones y arrancó
```
La primera vez tarda varios minutos (descarga imágenes y npm). El CMS aplica solo las migraciones (`alembic upgrade head`) al arrancar.

Comprueba: `https://api.tudominio.com/health` → `{"status":"ok"}` y `https://metricas.tudominio.com/health`.

## 6. Cargar tu contenido
Tu base de datos del servidor empieza vacía. Para pasar el contenido que ya tienes en local:
```bash
# en tu computadora:
docker exec -t <contenedor_postgres_local> pg_dump -U cms cms > cms.sql
scp -i tu-llave.pem cms.sql ubuntu@IP_DEL_SERVIDOR:~/app/
# en el servidor:
cd ~/app/deploy
docker compose stop cms
docker compose exec -T postgres psql -U cms -d cms -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
docker compose exec -T postgres psql -U cms -d cms < ../cms.sql
docker compose start cms
```
(Alternativa: crear el sitio de nuevo desde el panel.)

## 7. Panel en Vercel
1. Vercel → *Add New Project* → importa el repo `cms-front`.
2. Framework: Vite (lo detecta). Variable de entorno: `VITE_API_URL=https://api.tudominio.com` (sin "/" al final).
3. Deploy. Copia la URL que te da (`https://algo.vercel.app`) y ponla en `FRONT_ORIGIN` del `.env` del servidor; luego `docker compose up -d` para que el CMS la acepte.
4. Abre el panel: te pedirá la contraseña (`ADMIN_PASSWORD`).

## 8. Configurar el sitio y publicar
En el panel → Sitios: URL pública (`https://sunsytt.github.io`), repos del blog y de la landing, rama y diseño → Publicar → Generar → Publicar en GitHub. En el repo de destino, Settings → Pages → *Deploy from a branch* (la misma rama).

Las métricas empiezan a llegar cuando el blog publicado carga `https://metricas.tudominio.com/beacon.js`. Pon el dominio del blog en `COLLECT_ORIGINS`.

## Operación diaria
| Qué | Comando (en `~/app/deploy`) |
|---|---|
| Ver estado | `docker compose ps` |
| Ver errores | `docker compose logs --tail 100 cms` (o `builder`, `metrics`) |
| Reiniciar uno | `docker compose restart cms` |
| Actualizar código | `cd ../cms-api && git pull && cd ../deploy && docker compose up -d --build cms` |
| Cambió el `.env` | `docker compose up -d` |
| Respaldo de la base | `docker compose exec -T postgres pg_dump -U cms cms > respaldo-$(date +%F).sql` |

## Problemas frecuentes
- **No emite HTTPS / Caddy en bucle:** los dominios aún no apuntan a la IP, o los puertos 80/443 no están abiertos en el security group. `docker compose logs caddy`.
- **El panel dice "No se pudo conectar":** `FRONT_ORIGIN` no coincide exactamente con la URL de Vercel (sin "/" final), o `VITE_API_URL` está mal.
- **La generación falla con "killed" o se corta:** poca memoria; usa t3.medium o agrega swap.
- **Publicar en GitHub da 401/403/404/409:** token sin permiso sobre ese repo, repo mal escrito, o repo vacío (crea un README).

## Seguridad: lo mínimo
- Solo 22 (tu IP), 80 y 443 abiertos. Las bases y el Builder no tienen puertos publicados.
- `.env` solo en el servidor, nunca en GitHub. Contraseña del panel larga.
- Haz un respaldo de Postgres antes de actualizar.
- El **CMS debe ser una sola réplica** (el programador de publicaciones corre dentro de él).

## Lo que no se pudo probar
Las imágenes de Docker no se pudieron construir en el entorno donde se preparó esto (sin acceso a Docker Hub). Sí se comprobó: el `docker-compose.yml` es válido, las migraciones 0001→0005 corren (y se revierten) sobre PostgreSQL real, la API arranca con ellas, y la instalación de dependencias del Builder. Tu primer `docker compose up --build` es la prueba real; si falla, mándame `docker compose logs` del servicio que falló.
