# 🚢 Guía de despliegue

[⬅ Volver al README](../README.md)

Procedimiento para montar la plataforma completa desde cero en un servidor nuevo. Está pensado para que cualquier persona (un nuevo técnico, el cliente o la profesora) pueda reproducirlo siguiendo solo esta guía.

```mermaid
graph LR
    A["1. Requisitos"] --> B["2. Docker"]
    B --> C["3. DNS"]
    C --> D["4. Red y volúmenes"]
    D --> E["5. NPM"]
    E --> F["6. Servicios"]
    F --> G["7. Proxy hosts + SSL"]
    G --> H["8. Ajustes Nextcloud"]
    H --> I["9. Verificación"]
```

---

## 1. Requisitos previos

| Requisito | Detalle |
|---|---|
| Servidor | VPS Linux x86_64 (probado en Debian, OVH), mínimo 2 GB RAM (recomendado 4 GB) |
| Acceso | SSH con usuario `root` o con `sudo` |
| Dominio | Dominio propio con acceso a su zona DNS (aquí `aceblack.es` en Nominalia) |
| Puertos | 80, 81 y 443 TCP libres y permitidos en el cortafuegos |

Comprobar que los puertos están libres (no debe salir nada):

```bash
sudo ss -tlnp | grep -E ':80 |:81 |:443 '
```

---

## 2. Instalar Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
docker --version
docker compose version
```

---

## 3. Configurar el DNS

En el panel del registrador (Nominalia → Dominios → `aceblack.es` → Zona DNS) crear un registro **A** por servicio apuntando a la IP del servidor:

| Tipo | Nombre | Valor |
|---|---|---|
| A | `nube` | `141.227.179.52` |
| A | `ticket` | `141.227.179.52` |
| A | `ukuma` | `141.227.179.52` |
| A | `portainer` | `141.227.179.52` |

Comprobar la propagación (debe devolver la IP del servidor):

```bash
nslookup nube.aceblack.es
```

---

## 4. Preparar red, volúmenes y archivos

### 4.1 Clonar el repositorio

```bash
cd /home/sauron
git clone https://github.com/juanjvallemartinez-boop/plataforma.git
cp -r plataforma/{npm,nextcloud,osticket,uptime-kuma,portainer} /home/sauron/
```

### 4.2 Crear la red compartida del proxy

```bash
docker network create proxy
```

### 4.3 Crear los volúmenes externos

Los compose usan volúmenes declarados como `external` (heredados de una versión anterior). En un servidor nuevo hay que crearlos antes:

```bash
docker volume create nextcloud-kuma_nextcloud_data
docker volume create nextcloud-kuma_postgres_data
docker volume create nextcloud-kuma_uptime_kuma_data
docker volume create portainer_data
```

### 4.4 Crear los archivos de secretos

```bash
cp /home/sauron/nextcloud/.env.example /home/sauron/nextcloud/.env
cp /home/sauron/osticket/.env.example  /home/sauron/osticket/.env
```

Editar cada `.env` con contraseñas reales:

```bash
nano /home/sauron/nextcloud/.env
nano /home/sauron/osticket/.env
chmod 600 /home/sauron/*/.env
```

---

## 5. Desplegar Nginx Proxy Manager

```bash
cd /home/sauron/npm
docker compose up -d
```

Entrar en `http://<IP-servidor>:81`. Credenciales iniciales de NPM: `admin@example.com` / `changeme` (pide cambiarlas en el primer acceso).

---

## 6. Desplegar los servicios

Cada servicio se levanta desde su carpeta:

```bash
cd /home/sauron/nextcloud   && docker compose up -d
cd /home/sauron/osticket    && docker compose up -d
cd /home/sauron/uptime-kuma && docker compose up -d
cd /home/sauron/portainer   && docker compose up -d
```

Comprobar que todos los proyectos están en marcha:

```bash
docker compose ls
```

Resultado esperado:

```
NAME          STATUS        CONFIG FILES
nextcloud     running(2)    /home/sauron/nextcloud/compose.yml
npm           running(1)    /home/sauron/npm/compose.yml
osticket      running(2)    /home/sauron/osticket/compose.yml
portainer     running(1)    /home/sauron/portainer/compose.yml
uptime-kuma   running(1)    /home/sauron/uptime-kuma/compose.yml
```

Comprobar que las aplicaciones están en la red `proxy`:

```bash
docker network inspect proxy -f '{{range .Containers}}{{.Name}} {{end}}'
```

---

## 7. Crear los proxy hosts en NPM

En NPM → **Hosts → Proxy Hosts → Add Proxy Host**, uno por servicio:

| Domain Names | Scheme | Forward Hostname | Forward Port | Websockets |
|---|---|---|---|---|
| `nube.aceblack.es` | http | `nextcloud` | 80 | ✅ |
| `ticket.aceblack.es` | http | `osticket` | 80 | — |
| `ukuma.aceblack.es` | http | `uptime-kuma` | 3001 | ✅ **obligatorio** |
| `portainer.aceblack.es` | http | `portainer` | 9000 | ✅ |

En todos:
- **Details:** ✅ Block Common Exploits
- **SSL:** *Request a new SSL Certificate* · ✅ Force SSL · ✅ HTTP/2 Support · ✅ aceptar términos de Let's Encrypt

> En *Forward Hostname* se usa el **nombre del contenedor**, no una IP: Docker lo resuelve porque NPM y la aplicación comparten la red `proxy`.

---

## 8. Ajustes de Nextcloud tras el proxy

Nextcloud necesita saber que está detrás de un proxy HTTPS. Obtener el rango de la red `proxy`:

```bash
docker network inspect proxy -f '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
# 172.19.0.0/16
```

Aplicar la configuración (sustituyendo el rango si es distinto):

```bash
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nube.aceblack.es
docker exec -u www-data nextcloud php occ config:system:set overwriteprotocol --value=https
docker exec -u www-data nextcloud php occ config:system:set overwrite.cli.url --value=https://nube.aceblack.es
docker exec -u www-data nextcloud php occ config:system:set trusted_proxies 0 --value=172.19.0.0/16
```

Comprobar:

```bash
docker exec -u www-data nextcloud php occ config:system:get trusted_domains
```

> En una instalación nueva, la primera vez que se abre `https://nube.aceblack.es` Nextcloud pide crear la cuenta de administrador.

---

## 9. Verificación final

| Comprobación | Comando / acción | Resultado esperado |
|---|---|---|
| Contenedores en marcha | `docker ps --format "table {{.Names}}\t{{.Status}}"` | Todos `Up` |
| Solo 80/81/443 publicados | `docker ps --format "{{.Names}} {{.Ports}}" \| grep 0.0.0.0` | Solo `nginx-proxy-manager` |
| HTTPS de cada servicio | `curl -I https://nube.aceblack.es` | `HTTP/2 200` o `302` |
| Certificados | NPM → SSL Certificates | 4 certificados válidos |
| Navegador | Abrir las 4 URLs | Candado 🔒 y página de login |

---

## 10. Actualizar un servicio

```bash
cd /home/sauron/<servicio>
docker compose pull
docker compose up -d
docker image prune -f
```

> Antes de actualizar Nextcloud u osTicket, hacer copia de seguridad (ver [Manual §4](user_manual.md#4-copias-de-seguridad)).

---

## 11. Migración realizada (de la versión anterior)

La plataforma se reorganizó a partir de un despliegue previo en el que Nextcloud y Uptime Kuma compartían el proyecto `/home/sauron/stacks/nextcloud-kuma`. Pasos aplicados:

```bash
# Copia de seguridad previa
mkdir -p /root/backup-plataforma
cp -r /home/sauron/stacks /home/sauron/npm /home/sauron/osticket /home/sauron/portainer /root/backup-plataforma/
docker exec nextcloud-postgres pg_dump -U <usuario> nextcloud > /root/backup-plataforma/nextcloud.sql

# Uptime Kuma a su propio proyecto (mismo volumen)
docker stop uptime-kuma && docker rm uptime-kuma
cd /home/sauron/uptime-kuma && docker compose up -d

# Nextcloud a su propio proyecto, en la red proxy y sin puerto 8080
cd /home/sauron/stacks/nextcloud-kuma && docker compose down     # sin -v: los volúmenes se conservan
cd /home/sauron/nextcloud && docker compose up -d

# Portainer sin el puerto 9000 y osTicket con .env
cd /home/sauron/portainer && docker compose up -d
cd /home/sauron/osticket  && docker compose up -d
```
