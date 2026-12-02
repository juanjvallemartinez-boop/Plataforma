# 🏢 Plataforma de servicios autohospedados — aceblack.es

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Nginx Proxy Manager](https://img.shields.io/badge/Nginx%20Proxy%20Manager-F15833?logo=nginxproxymanager&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?logo=nextcloud&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.11-003545?logo=mariadb&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/HTTPS-Let's%20Encrypt-003A70?logo=letsencrypt&logoColor=white)

> Proyecto de la práctica **PI-1 · Documentación y gestión del conocimiento**
> 2º CFGS ASIR · IES Politécnico Jesús Marín · Curso 2026-27

Plataforma que proporciona a una pequeña empresa sus servicios básicos de TI — **nube de archivos, soporte técnico, monitorización y gestión de contenedores** — desplegada con **Docker Compose** en un VPS propio y publicada con **HTTPS** a través de un **proxy inverso**.

---

## 🌐 Servicios

| Servicio | URL | Función |
|---|---|---|
| ☁️ **Nextcloud** | https://nube.aceblack.es | Nube privada de archivos (tipo Google Drive) |
| 🎫 **osTicket** | https://ticket.aceblack.es | Gestión de incidencias y soporte técnico |
| 📈 **Uptime Kuma** | https://ukuma.aceblack.es | Monitorización de disponibilidad de los servicios |
| 🐳 **Portainer** | https://portainer.aceblack.es | Administración web de Docker |
| 🔀 **Nginx Proxy Manager** | panel en el puerto 81 | Proxy inverso y certificados SSL |

```mermaid
graph LR
    U["👤 Usuarios"] -->|HTTPS 443| NPM["🔀 Nginx Proxy Manager"]
    NPM --> NC["☁️ Nextcloud"]
    NPM --> OT["🎫 osTicket"]
    NPM --> UK["📈 Uptime Kuma"]
    NPM --> PT["🐳 Portainer"]
    NC --> PG[("PostgreSQL")]
    OT --> MDB[("MariaDB")]
```

---

## 🧰 Tecnologías

| Tecnología | Uso |
|---|---|
| **Debian (VPS OVH)** | Sistema operativo del servidor |
| **Docker + Docker Compose** | Contenedores y despliegue declarativo, un proyecto por servicio |
| **Nginx Proxy Manager** | Proxy inverso, enrutado por subdominio, certificados Let's Encrypt |
| **PostgreSQL 16 / MariaDB 10.11** | Bases de datos de Nextcloud y osTicket |
| **Nominalia (DNS)** | Registros A de los subdominios de `aceblack.es` |
| **Mermaid.js** | Diagramas como código en esta documentación |

---

## 📚 Documentación

| Documento | Contenido |
|---|---|
| [🏗️ Arquitectura](docs/architecture.md) | Diagramas, redes, volúmenes, puertos y modelo de datos |
| [🚢 Despliegue](docs/deployment.md) | Guía paso a paso para montar la plataforma desde cero |
| [📖 Manual de usuario](docs/user_manual.md) | Uso de cada servicio, operación, copias de seguridad y troubleshooting |

---

## 📁 Estructura del repositorio

```
plataforma/
├── README.md
├── .gitignore              ← Excluye los .env y los datos de NPM
├── npm/
│   └── compose.yml
├── nextcloud/
│   ├── compose.yml
│   └── .env.example        ← Plantilla de variables (copiar a .env)
├── osticket/
│   ├── compose.yml
│   └── .env.example
├── uptime-kuma/
│   └── compose.yml
├── portainer/
│   └── compose.yml
└── docs/
    ├── architecture.md
    ├── deployment.md
    └── user_manual.md
```

Cada carpeta corresponde a `/home/sauron/<servicio>/` en el servidor.

> 🔐 **Secretos:** las contraseñas nunca están en el repositorio. Cada servicio lee sus credenciales de un archivo `.env` que solo existe en el servidor; en Git se publica un `.env.example` con valores de ejemplo.

---

## ⚡ Inicio rápido

```bash
git clone https://github.com/juanjvallemartinez-boop/plataforma.git
cd plataforma
docker network create proxy
cd npm && docker compose up -d
```

El procedimiento completo está en [docs/deployment.md](docs/deployment.md).

---

## 🔎 Repositorio de referencia

Para estructurar la documentación he tomado como referencia **[docker/awesome-compose](https://github.com/docker/awesome-compose)** (un ejemplo por carpeta, cada uno con su `compose.yaml` y README) y la documentación oficial de **[NginxProxyManager/nginx-proxy-manager](https://github.com/NginxProxyManager/nginx-proxy-manager)**.

---

## 👤 Autor

**Juan Jesús** · GitHub: [juanjvallemartinez-boop](https://github.com/juanjvallemartinez-boop) · Docker Hub: [juanjesus111](https://hub.docker.com/u/juanjesus111)
