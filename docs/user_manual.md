# 📖 Manual de usuario y operación

[⬅ Volver al README](../README.md)

Este manual está dividido por rol: **empleado** (usa los servicios), **técnico de soporte** (atiende tickets) y **administrador** (mantiene la plataforma).

---

## 1. Accesos

| Servicio | URL | Quién lo usa |
|---|---|---|
| Nextcloud | https://nube.aceblack.es | Todos los empleados |
| osTicket (portal de usuarios) | https://ticket.aceblack.es | Todos los empleados |
| osTicket (panel de agentes) | https://ticket.aceblack.es/scp | Técnicos de soporte |
| Uptime Kuma | https://ukuma.aceblack.es | Administrador |
| Portainer | https://portainer.aceblack.es | Administrador |
| Nginx Proxy Manager | http://141.227.179.52:81 | Administrador |

---

## 2. Guía para empleados

### 2.1 Nextcloud — guardar y compartir archivos

1. Entrar en https://nube.aceblack.es con el usuario que facilita el administrador.
2. **Subir un archivo:** botón **+ Nuevo → Subir archivo**, o arrastrarlo a la ventana.
3. **Crear una carpeta:** **+ Nuevo → Nueva carpeta**.
4. **Compartir con un compañero:** icono de compartir junto al archivo → escribir el nombre del usuario.
5. **Compartir con alguien externo:** icono de compartir → **Compartir enlace** → copiar el enlace (se puede poner contraseña y fecha de caducidad).

<!-- Sustituir por capturas reales -->
![Nextcloud - archivos](img/nextcloud-archivos.png)

> También existen clientes de escritorio y móvil: introducir como servidor `https://nube.aceblack.es`.

### 2.2 osTicket — pedir ayuda al soporte técnico

1. Entrar en https://ticket.aceblack.es.
2. Pulsar **Abrir un nuevo ticket**.
3. Rellenar el correo, el tema de ayuda y una descripción clara del problema (qué ocurre, desde cuándo, captura si es posible).
4. Guardar el **número de ticket** que se muestra.
5. Para consultar el estado: **Comprobar estado del ticket** con el correo y el número.

![osTicket - nuevo ticket](img/osticket-nuevo.png)

---

## 3. Guía para el técnico de soporte (osTicket)

1. Entrar en https://ticket.aceblack.es/scp con la cuenta de agente.
2. En **Tickets → Abiertos** aparecen las incidencias pendientes.
3. Abrir el ticket → **Asignar** a un agente → **Responder** al usuario.
4. Cuando se resuelva, cambiar el estado a **Cerrado**.

```mermaid
stateDiagram-v2
    [*] --> Abierto: el empleado crea el ticket
    Abierto --> Asignado: el agente lo asume
    Asignado --> EsperandoUsuario: se pide más información
    EsperandoUsuario --> Asignado: el usuario responde
    Asignado --> Cerrado: incidencia resuelta
    Cerrado --> Abierto: se reabre
    Cerrado --> [*]
```

---

## 4. Guía del administrador

### 4.1 Operación diaria

| Tarea | Comando |
|---|---|
| Estado de todos los proyectos | `docker compose ls` |
| Estado de los contenedores | `docker ps --format "table {{.Names}}\t{{.Status}}"` |
| Logs de un servicio | `cd /home/sauron/<servicio> && docker compose logs -f` |
| Reiniciar un servicio | `cd /home/sauron/<servicio> && docker compose restart` |
| Consumo de recursos | `docker stats --no-stream` |
| Espacio en disco de Docker | `docker system df` |
| Comandos de Nextcloud | `docker exec -u www-data nextcloud php occ <comando>` |

### 4.2 Monitorización (Uptime Kuma)

En https://ukuma.aceblack.es hay un monitor por servicio (tipo HTTP(s), cada 60 s). Si un servicio deja de responder, el monitor pasa a rojo y se registra la caída.

Para añadir un monitor: **+ Añadir monitor → HTTP(s) →** URL del servicio → Guardar.

### 4.3 Gestión de usuarios de Nextcloud

```bash
# Listar usuarios
docker exec -u www-data nextcloud php occ user:list

# Crear un usuario
docker exec -it -u www-data nextcloud php occ user:add --display-name="Empleado 1" empleado1

# Restablecer contraseña
docker exec -it -u www-data nextcloud php occ user:resetpassword empleado1
```

### 4.4 Copias de seguridad

```bash
mkdir -p /root/backups && cd /root/backups
FECHA=$(date +%F)

# Base de datos de Nextcloud (PostgreSQL)
docker exec nextcloud-postgres pg_dump -U frodo nextcloud > nextcloud-db-$FECHA.sql

# Base de datos de osTicket (MariaDB)
docker exec osticket-db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" osticket' > osticket-db-$FECHA.sql

# Archivos de Nextcloud (volumen)
docker run --rm -v nextcloud-kuma_nextcloud_data:/datos -v /root/backups:/backup alpine \
  tar czf /backup/nextcloud-files-$FECHA.tar.gz -C /datos .

# Configuración de NPM y certificados
tar czf npm-$FECHA.tar.gz -C /home/sauron npm
```

**Restaurar la base de datos de Nextcloud:**

```bash
docker exec -u www-data nextcloud php occ maintenance:mode --on
cat nextcloud-db-FECHA.sql | docker exec -i nextcloud-postgres psql -U frodo nextcloud
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

---

## 5. Resolución de problemas (troubleshooting)

```mermaid
graph TD
    A["❌ Un servicio no carga"] --> B{"¿El dominio resuelve<br/>a 141.227.179.52?<br/>(nslookup)"}
    B -->|No| B1["Revisar registro A<br/>en Nominalia"]
    B -->|Sí| C{"¿Qué error sale?"}
    C -->|"502 Bad Gateway"| D["NPM no llega al contenedor"]
    D --> D1["docker ps: ¿está Up?<br/>¿está en la red proxy?"]
    C -->|"Error de certificado"| E["Revisar SSL en NPM<br/>¿puerto 80 abierto?"]
    C -->|"Dominio no de confianza"| F["Añadir a trusted_domains<br/>de Nextcloud"]
    C -->|"Página en blanco / no conecta"| G["Websockets activado<br/>en el proxy host"]
```

| Síntoma | Causa probable | Solución |
|---|---|---|
| **502 Bad Gateway** | El contenedor está parado o no está en la red `proxy` | `docker ps`; `docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' <contenedor>`; levantar con `docker compose up -d` |
| **Acceso mediante un dominio no fiable** (Nextcloud) | Falta el dominio en `trusted_domains` | `occ config:system:set trusted_domains N --value=<dominio>` |
| Nextcloud genera enlaces `http://` o bucle de redirección | Falta `overwriteprotocol=https` | Ver [Despliegue §8](deployment.md#8-ajustes-de-nextcloud-tras-el-proxy) |
| Uptime Kuma se queda cargando | *Websockets Support* desactivado en NPM | Editar el proxy host y activarlo |
| Fallo al pedir certificado Let's Encrypt | El DNS aún no apunta al servidor o el puerto 80 está cerrado | `nslookup <dominio>`; comprobar que NPM publica el 80 |
| Tras recrear un servicio "faltan" los datos | El compose creó un volumen nuevo en vez de usar el existente | Revisar `volumes: external: true` y `name:` en el compose; `docker volume ls` |
| `network proxy declared as external, but could not be found` | No existe la red compartida | `docker network create proxy` |
| osTicket no conecta con la base de datos | `osticket-db` aún arrancando o `.env` incorrecto | `docker compose logs osticket-db`; revisar `.env` |
| Variables vacías (`${DB_PASSWORD}`) | Se ejecutó Compose fuera de la carpeta del `.env` | Ejecutar `docker compose` desde `/home/sauron/<servicio>` |
| `port is already allocated` | Otro proceso usa 80/443 | `sudo ss -tlnp \| grep -E ':80 \|:443 '` |
