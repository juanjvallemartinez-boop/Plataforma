# 🏗️ Arquitectura

[⬅ Volver al README](../README.md)

---

## 1. Visión general

Todos los servicios se ejecutan en contenedores Docker en un único VPS. El único punto de entrada desde Internet es **Nginx Proxy Manager (NPM)**, que recibe el tráfico HTTPS en el puerto 443 y lo reenvía al contenedor correspondiente según el **subdominio** solicitado.

```mermaid
graph TB
    Internet((🌍 Internet))
    DNS["📇 DNS Nominalia<br/>*.aceblack.es → 141.227.179.52"]

    Internet -.->|resolución| DNS
    Internet -->|"HTTPS :443 / HTTP :80"| NPM

    subgraph VPS["🖥️ VPS OVH · Debian · 141.227.179.52"]
        NPM["🔀 Nginx Proxy Manager<br/>+ Let's Encrypt"]

        subgraph proxy["Red Docker: proxy (172.19.0.0/16)"]
            NC["☁️ nextcloud :80"]
            OT["🎫 osticket :80"]
            UK["📈 uptime-kuma :3001"]
            PT["🐳 portainer :9000"]
        end

        subgraph nci["Red: nextcloud-interna"]
            PG[("🐘 nextcloud-postgres<br/>PostgreSQL 16")]
        end

        subgraph oti["Red: osticket-interna"]
            MDB[("🦭 osticket-db<br/>MariaDB 10.11")]
        end

        SOCK["/var/run/docker.sock"]
    end

    NPM -->|nube.aceblack.es| NC
    NPM -->|ticket.aceblack.es| OT
    NPM -->|ukuma.aceblack.es| UK
    NPM -->|portainer.aceblack.es| PT
    NC --> PG
    OT --> MDB
    PT --> SOCK
    UK -.->|comprueba| NC
    UK -.->|comprueba| OT
```

---

## 2. Componentes

| Contenedor | Imagen | Proyecto Compose | Función |
|---|---|---|---|
| `nginx-proxy-manager` | `jc21/nginx-proxy-manager:latest` | `npm` | Proxy inverso, SSL, enrutado por dominio |
| `nextcloud` | `nextcloud:latest` | `nextcloud` | Nube de archivos |
| `nextcloud-postgres` | `postgres:16` | `nextcloud` | Base de datos de Nextcloud |
| `osticket` | `devinsolutions/osticket:latest` | `osticket` | Sistema de tickets de soporte |
| `osticket-db` | `mariadb:10.11` | `osticket` | Base de datos de osTicket |
| `uptime-kuma` | `louislam/uptime-kuma:latest` | `uptime-kuma` | Monitorización |
| `portainer` | `portainer/portainer-ce:latest` | `portainer` | Gestión de Docker vía web |

Cada servicio es un **proyecto Compose independiente** (`/home/sauron/<servicio>/compose.yml`): se puede actualizar, parar o restaurar uno sin afectar a los demás.

---

## 3. Flujo de una petición

```mermaid
sequenceDiagram
    actor U as 👤 Usuario
    participant D as DNS Nominalia
    participant N as Nginx Proxy Manager
    participant C as Contenedor nextcloud
    participant DB as nextcloud-postgres

    U->>D: ¿IP de nube.aceblack.es?
    D-->>U: 141.227.179.52
    U->>N: GET https://nube.aceblack.es (TLS :443)
    Note over N: Descifra TLS con el certificado<br/>Let's Encrypt del dominio
    N->>C: GET http://nextcloud:80 (red proxy)
    C->>DB: Consulta SQL (red nextcloud-interna)
    DB-->>C: Datos
    C-->>N: Respuesta HTML
    N-->>U: Respuesta cifrada (HTTPS)
```

1. El DNS resuelve todos los subdominios a la misma IP.
2. NPM termina el TLS y decide el destino por la cabecera `Host`.
3. NPM llega a los contenedores **por su nombre** (`nextcloud`, `osticket`…) gracias al DNS interno de Docker en la red `proxy`.

---

## 4. Redes Docker

| Red | Tipo | Contenedores | Propósito |
|---|---|---|---|
| `proxy` | bridge, **externa** (creada a mano) | NPM, nextcloud, osticket, uptime-kuma, portainer | Comunicación del proxy con las aplicaciones |
| `nextcloud_nextcloud-interna` | bridge (Compose) | nextcloud, nextcloud-postgres | Acceso de Nextcloud a su base de datos |
| `osticket_osticket-interna` | bridge (Compose) | osticket, osticket-db | Acceso de osTicket a su base de datos |

**Principio de aislamiento:** las bases de datos **no** están en la red `proxy`. Ni NPM ni el resto de aplicaciones pueden llegar a ellas; solo su propia aplicación. Las aplicaciones con base de datos están en **dos redes** a la vez: la del proxy (para recibir peticiones) y la interna (para hablar con su BD).

```mermaid
graph LR
    subgraph proxy["red proxy"]
        NPM["NPM"]
        NC["nextcloud"]
        OT["osticket"]
        UK["uptime-kuma"]
        PT["portainer"]
    end
    subgraph nci["nextcloud-interna"]
        NC2["nextcloud"]
        PG[("postgres")]
    end
    subgraph oti["osticket-interna"]
        OT2["osticket"]
        MDB[("mariadb")]
    end
    NC === NC2
    OT === OT2
    NC2 --> PG
    OT2 --> MDB
```

*(Las líneas dobles representan el mismo contenedor conectado a dos redes.)*

---

## 5. Puertos

| Puerto host | Contenedor | Uso | Expuesto a Internet |
|---|---|---|---|
| **80/tcp** | nginx-proxy-manager | HTTP → redirección a HTTPS y validación Let's Encrypt | Sí |
| **443/tcp** | nginx-proxy-manager | HTTPS de todos los servicios | Sí |
| **81/tcp** | nginx-proxy-manager | Panel de administración de NPM | Sí (ver mejoras) |

El resto de servicios **no publica puertos** en el host: solo son accesibles a través del proxy. Antes de la reorganización Nextcloud publicaba el `8080` y Portainer el `9000`; se eliminaron (ver *ADR-001* en la wiki del proyecto).

---

## 6. Almacenamiento (volúmenes)

| Volumen / ruta | Tipo | Contenedor | Contenido |
|---|---|---|---|
| `/home/sauron/npm/data` | bind mount | NPM | Configuración de proxy hosts y base de datos interna de NPM |
| `/home/sauron/npm/letsencrypt` | bind mount | NPM | Certificados SSL |
| `nextcloud-kuma_nextcloud_data` | volumen | nextcloud | Código, configuración (`config.php`) y archivos de usuarios |
| `nextcloud-kuma_postgres_data` | volumen | nextcloud-postgres | Datos de PostgreSQL |
| `osticket_osticket_db` | volumen | osticket-db | Datos de MariaDB |
| `nextcloud-kuma_uptime_kuma_data` | volumen | uptime-kuma | Monitores e historial (SQLite) |
| `portainer_data` | volumen | portainer | Configuración y usuarios de Portainer |

> Los volúmenes con prefijo `nextcloud-kuma_` se crearon en una versión anterior en la que Nextcloud y Uptime Kuma compartían proyecto. Al separarlos se reutilizaron declarándolos como `external` con su nombre original, para no perder datos.

---

## 7. Modelo de datos

```mermaid
erDiagram
    NEXTCLOUD ||--|| POSTGRESQL : "usa (BD nextcloud)"
    OSTICKET ||--|| MARIADB : "usa (BD osticket)"
    UPTIME_KUMA ||--|| SQLITE : "fichero interno"
    NPM ||--|| SQLITE_NPM : "fichero interno"
    PORTAINER ||--|| BOLTDB : "fichero interno"

    POSTGRESQL {
        string base_datos "nextcloud"
        string tablas "oc_users, oc_filecache, oc_share..."
    }
    MARIADB {
        string base_datos "osticket"
        string tablas "ost_ticket, ost_user, ost_staff..."
    }
```

| Aplicación | Motor | Base de datos | Dónde se guarda |
|---|---|---|---|
| Nextcloud | PostgreSQL 16 | `nextcloud` | Volumen `nextcloud-kuma_postgres_data` (los **archivos** de usuario van en `nextcloud-kuma_nextcloud_data`) |
| osTicket | MariaDB 10.11 | `osticket` | Volumen `osticket_osticket_db` |
| Uptime Kuma | SQLite | `kuma.db` | Volumen `nextcloud-kuma_uptime_kuma_data` |
| NPM | SQLite | `database.sqlite` | `npm/data` |
| Portainer | BoltDB | `portainer.db` | Volumen `portainer_data` |

---

## 8. Seguridad

| Medida | Implementación |
|---|---|
| Cifrado en tránsito | HTTPS con Let's Encrypt en todos los servicios, *Force SSL* activado |
| Superficie de ataque mínima | Solo 80, 81 y 443 publicados |
| Aislamiento de bases de datos | Redes internas por aplicación, fuera de la red del proxy |
| Gestión de secretos | Credenciales en `.env` (excluido de Git con `.gitignore`) |
| Proxy de confianza | Nextcloud configurado con `trusted_proxies` y `overwriteprotocol=https` |
| Filtrado básico | *Block Common Exploits* activado en NPM |

### Mejoras pendientes

- Restringir el puerto **81** (panel de NPM) a IPs concretas o publicarlo también tras el proxy.
- Fijar versiones de imagen (evitar `:latest`) para despliegues reproducibles.
- Copias de seguridad automáticas y externas al VPS.
