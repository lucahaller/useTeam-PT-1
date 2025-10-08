# :test_tube: Prueba Técnica – Tablero Kanban Colaborativo en Tiempo Real

## :dart: Objetivo

Desarrollar una aplicación tipo **Trello** con soporte para **colaboración en tiempo real**, que incluya columnas personalizables, tarjetas movibles y funcionalidad de drag & drop fluida.

---

## :gear: Tecnologías Requeridas / Usadas

### Frontend

* **React.js** con **Vite**
* **@hello-pangea/dnd** para drag & drop
* **react-hot-toast** para notificaciones
* **react-icons** para íconos
* **socket.io-client** para comunicación WebSocket
* **lodash.debounce** para optimización de eventos

### Backend

* **NestJS**
* **Socket.io** y **@nestjs/platform-socket.io** para comunicación en tiempo real
* **Mongoose** para MongoDB
* **Axios** para peticiones HTTP
* **Nodemailer** para envío de emails

### N8N

* Automatización de flujos de trabajo
* Webhooks
* CSV Generation
* Email Service

---

## :mailbox: Funcionalidad Adicional

### Exportación de Backlog vía Email en CSV

Implementada mediante **N8N**, disparada desde el frontend y procesada en backend.

#### Flujo:

```
[Frontend] → [NestJS API] → [N8N Webhook] → [Data Extraction] → [CSV Generation] → [Email Delivery] → [User Notification]
```

---

## :gear: Instalación y Configuración

### :package: Requisitos Previos

* Node.js v18+
* npm o yarn
* Docker

### :arrow_forward: Clonar Proyecto

```bash
mkdir useTeam-PT
cd useTeam-PT
git clone https://github.com/<tu-usuario>/<tu-fork>.git .
```

### :arrow_forward: Instalar Dependencias

```bash
cd backend
npm install
cd ../frontend
npm install
```

### :wrench: Variables de Entorno

Copiar y configurar `.env` desde `.env.example` para backend y frontend.

### :whale: Levantar Servicios con Docker Compose

```bash
docker compose build
docker compose up
```

Contendrá servicios para:

* MongoDB
* N8N
* Backend
* Frontend

---

## :rocket: Ejecución

**Backend**:

```bash
cd backend
npm run start:dev
```

**Frontend**:

```bash
cd frontend
npm run dev
```

**N8N**:

```bash
docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n:latest
```

---

## :memo: Estructura del Proyecto

```
useTeam-PT/
├── README.md
├── .env.example
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   └── ...
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   └── ...
├── n8n/
│   ├── workflow.json
│   └── setup-instructions.md
└── docker-compose.yml
```

---

## :lock: Finalización

Invitar a los colaboradores:

* [rodriguezibrahin3@gmail.com](mailto:rodriguezibrahin3@gmail.com)
* [jonnahuel78@gmail.com](mailto:jonnahuel78@gmail.com)
* [administracion@useteam.io](mailto:administracion@useteam.io)

No realizar más commits después.

---

## :brain: Evaluación

Se evaluará:

* Uso efectivo de Socket.io y WebSockets
* Arquitectura clara y modular
* Calidad de código y experiencia UX

---

## :pushpin: Recomendaciones

* Mantener código limpio
* Comentarios claros
* Optimizar experiencia de usuario

---

¡Buena suerte! :rocket:
