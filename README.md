# Seafile 11 + OnlyOffice + Nginx Proxy Manager (HTTPS) — Guía paso a paso (Docker)

Esta guía documenta una instalación **funcional** de:

- **Seafile 11** en Docker (`seafileltd/seafile-mc:11.0-latest`)
- **MariaDB** + **Memcached**
- **OnlyOffice DocumentServer** en Docker
- **HTTPS** y **subdominios** mediante **Nginx Proxy Manager (NPM)**

✅ Resultado: acceso por HTTPS, subida/descarga estable, y **edición real** (docx/xlsx/pptx) con OnlyOffice.

---

## 1) Requisitos

- Raspberry Pi / Linux con Docker y Docker Compose (plugin) instalados
- Un dominio/subdominios (ej. DuckDNS) apuntando a tu IP pública
- **Nginx Proxy Manager** ya funcionando en tu host Docker (en su propio stack)
- Puertos abiertos/reenviados hacia NPM:
  - 80 (HTTP) y 443 (HTTPS) desde Internet hacia el contenedor de NPM

> Nota: en este enfoque **Seafile y OnlyOffice NO exponen HTTPS directamente**. Todo el HTTPS lo gestiona NPM.

---

## 2) Diseño recomendado (sin “/seafhttp” en rutas)

Para evitar problemas con proxies por sub-path, se recomienda separar por subdominios:

| Servicio | Subdominio público | Backend interno (Docker) |
|---|---|---|
| Seafile Web (Seahub) | `https://seafile.genbyte.duckdns.org` | `seafile:80` |
| Seafile FileServer | `https://files.genbyte.duckdns.org` | `seafile:8082` |
| OnlyOffice | `https://onlyoffice.genbyte.duckdns.org` | `onlyoffice:80` |

Esto simplifica NPM y hace la integración **mucho más estable**.

---

## 3) Estructura de directorios (volúmenes persistentes)

En tu host (ejemplo real usando `/opt/`):

```bash
/opt/seafile/                 # stack docker-compose.yml
/opt/seafile-data/            # datos persistentes de Seafile
/opt/seafile-mysql/db/        # datos persistentes MariaDB
/opt/onlyoffice/data/         # data OnlyOffice
/opt/onlyoffice/logs/         # logs OnlyOffice
```

> Puedes usar otra ruta (p. ej. `~/docker/...`). Mantén permisos correctos.

---

## 4) docker-compose.yml (Seafile + DB + Memcached + OnlyOffice)

📌 **Importante**: no publiques OnlyOffice a Internet por `8888:80` si vas a usar NPM.  
Puedes mantenerlo por comodidad interna, pero lo ideal es **no exponerlo**.

Ejemplo basado en tu compose (con secretos en placeholders):

```yaml
services:
  db:
    image: mariadb:10.11
    container_name: seafile-mysql
    environment:
      - MYSQL_ROOT_PASSWORD=CHANGE_ME_DB_ROOT
      - MYSQL_LOG_CONSOLE=true
      - MARIADB_AUTO_UPGRADE=1
    volumes:
      - /opt/seafile-mysql/db:/var/lib/mysql
    networks:
      - seafile-net

  memcached:
    image: memcached:1.6.18
    container_name: seafile-memcached
    entrypoint: memcached -m 256
    networks:
      - seafile-net

  seafile:
    image: seafileltd/seafile-mc:11.0-latest
    container_name: seafile
    ports:
      - "8200:80"   # opcional (acceso local). Si usas NPM, no es imprescindible.
    volumes:
      - /opt/seafile-data:/shared
    environment:
      - DB_HOST=db
      - DB_ROOT_PASSWD=CHANGE_ME_DB_ROOT
      - TIME_ZONE=Etc/UTC
      - SEAFILE_ADMIN_EMAIL=me@example.com
      - SEAFILE_ADMIN_PASSWORD=CHANGE_ME_ADMIN_PASS
      - SEAFILE_SERVER_LETSENCRYPT=false
      - SEAFILE_SERVER_HOSTNAME=seafile.genbyte.duckdns.org
    depends_on:
      - db
      - memcached
    networks:
      - seafile-net

  onlyoffice:
    image: onlyoffice/documentserver:latest
    container_name: onlyoffice
    restart: unless-stopped
    # ports:
    #   - "8888:80"  # opcional: acceso local. Con NPM no hace falta.
    environment:
      - JWT_ENABLED=true
      - JWT_SECRET=CHANGE_ME_JWT_SECRET
      - ALLOW_PRIVATE_IP_ADDRESS=true
      - ALLOW_META_IP_ADDRESS=true
      - USE_UNAUTHORIZED_STORAGE=true
    volumes:
      - /opt/onlyoffice/data:/var/www/onlyoffice/Data
      - /opt/onlyoffice/logs:/var/log/onlyoffice
    networks:
      - seafile-net

networks:
  seafile-net:
```

Levantar el stack:

```bash
cd /opt/seafile
docker compose up -d
```

---

## 5) Configurar Seafile para HTTPS detrás de NPM + OnlyOffice

Archivo real en tu instalación:

```bash
/opt/seafile-data/seafile/conf/seahub_settings.py
```

Ejemplo (limpio y funcional). **Sustituye dominios y secretos**:

```python
# -*- coding: utf-8 -*-

SECRET_KEY = "CHANGE_ME_SECRET_KEY"

SERVICE_URL = "https://seafile.genbyte.duckdns.org"
FILE_SERVER_ROOT = "https://files.genbyte.duckdns.org"

# Proxy HTTPS (NPM) -> Seafile en HTTP
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')

# Hosts/CSRF
ALLOWED_HOSTS = ['seafile.genbyte.duckdns.org']
CSRF_TRUSTED_ORIGINS = ['https://seafile.genbyte.duckdns.org']
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_SAMESITE = 'Strict'

# ---------- OnlyOffice ----------
ENABLE_ONLYOFFICE = True

# CRÍTICO: URL interna Docker para decidir modo edición
ONLYOFFICE_SERVER_URL = 'http://onlyoffice'

# URL pública por HTTPS para cargar el api.js en el navegador
ONLYOFFICE_APIJS_URL = (
    'https://onlyoffice.genbyte.duckdns.org'
    '/web-apps/apps/api/documents/api.js'
)

ONLYOFFICE_JWT_SECRET = 'CHANGE_ME_JWT_SECRET'
ONLYOFFICE_JWT_HEADER = 'Authorization'

ONLYOFFICE_FILE_EXTENSION = (
    'doc', 'docx',
    'ppt', 'pptx',
    'xls', 'xlsx',
    'odt', 'ods', 'odp'
)

ONLYOFFICE_EDIT_FILE_EXTENSION = (
    'docx',
    'pptx',
    'xlsx'
)
```

Aplicar cambios:

```bash
docker restart seafile
```

---

## 6) Nginx Proxy Manager (NPM): 3 Proxy Hosts (sin Custom Locations)

### 6.1) Proxy Host: Seafile (web)
- **Domain**: `seafile.genbyte.duckdns.org`
- **Scheme**: `http`
- **Forward Hostname/IP**: `seafile`
- **Forward Port**: `80`
- Marcar: ✅ Websockets Support (si está), ✅ Block Common Exploits (opcional)
- SSL:
  - Solicitar certificado Let’s Encrypt
  - ✅ Force SSL
  - ✅ HTTP/2

### 6.2) Proxy Host: FileServer (descargas/OnlyOffice)
- **Domain**: `files.genbyte.duckdns.org`
- **Scheme**: `http`
- **Forward Hostname/IP**: `seafile`
- **Forward Port**: `8082`
- SSL: igual (Let’s Encrypt + Force SSL)

> Este host es el reemplazo “limpio” de usar `/seafhttp` en subpath.

### 6.3) Proxy Host: OnlyOffice
- **Domain**: `onlyoffice.genbyte.duckdns.org`
- **Scheme**: `http`
- **Forward Hostname/IP**: `onlyoffice`
- **Forward Port**: `80`
- SSL: Let’s Encrypt + Force SSL

---

## 7) Pruebas rápidas

### 7.1) Comprobar OnlyOffice
Abrir en el navegador:

- `https://onlyoffice.genbyte.duckdns.org/welcome/`

Debe mostrar “Document Server is running”.

### 7.2) Comprobar FileServer
Abrir:

- `https://files.genbyte.duckdns.org/`

No debe dar **404**. (Puede devolver vacío/403/400; eso es aceptable.)

### 7.3) Editar un documento desde Seafile
- Subir un `test.docx` o `test.xlsx`
- Abrirlo desde Seafile
- Debe aparecer la interfaz completa de OnlyOffice y permitir edición/guardado

---

## 8) Errores típicos y soluciones

### “Se abre pero solo en vista (sin edición)”
✅ Solución clave:
- Asegúrate de tener:
  - `ONLYOFFICE_SERVER_URL = 'http://onlyoffice'`
  - `ONLYOFFICE_EDIT_FILE_EXTENSION = ('docx','pptx','xlsx')`
- Reinicia: `docker restart seafile`

### “No se puede acceder al archivo en este momento”
Suele ser FileServer inaccesible.
- Revisa `FILE_SERVER_ROOT` (recomendado `https://files...`)
- Revisa NPM: `files.*` debe apuntar a `seafile:8082`

### NPM no arranca: “host not found in upstream …”
Esto ocurre si NPM apunta a nombres (`seafile`, `onlyoffice`) pero **no está en la misma red docker**.
- Conecta la red de NPM a la red de Seafile, o usa IP interna.
- Recomendado: conectar redes (con cuidado) o usar una red compartida.

---

## 9) Comandos útiles

Ver redes:
```bash
docker network ls
docker network inspect seafile_seafile-net
```

Ver logs:
```bash
docker logs seafile --tail=100
docker logs onlyoffice --tail=100
```

Reinicios:
```bash
docker restart seafile
docker restart onlyoffice
docker restart nginx-proxy-manager
```

---

## 10) Notas de seguridad (recomendado)
- Usa un `JWT_SECRET` largo y aleatorio (p. ej. 40+ chars)
- Mantén Seafile/OnlyOffice actualizados
- Restringe acceso a puertos locales (si publicas 8200/8888)

---

### ✅ Estado final “golden”
- Seafile por HTTPS: `seafile.*`
- FileServer por HTTPS: `files.*`
- OnlyOffice por HTTPS: `onlyoffice.*`
- `ONLYOFFICE_SERVER_URL` interno Docker para edición
- Sin hacks de `/seafhttp` en NPM
