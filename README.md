# PreTriage Backend

Backend del sistema de preclasificación de síntomas y admisión para guardias hospitalarias, diseñado para reducir esperas y ordenar la cola de atención antes de llegar al mostrador.

* **Pacientes:** cargan síntomas previos, ven tiempos estimados y eligen centro de salud.
* **Médicos:** acceden anticipadamente al caso y la historia clínica para agilizar el triage.
* **Recepcionistas:** incorporan ingresos presenciales y mantienen la cola dinámica actualizada.

**Mi aporte:** Backend Sr. y Product Owner Sr., dentro de un equipo de 4 personas junto a Matías Canevaro (QA/Scrum), Valentín Manfredi (Mobile/Arquitectura) y Matías Vidaurre (Frontend/PM).

---

## 🎯 Sobre el proyecto

**Objetivo del proyecto:**  
Desarrollar un sistema de preclasificación de síntomas de pacientes en hospitales (PreTriage).

**Objetivo del producto:**  
Facilitar el proceso de admisión y triage en guardias hospitalarias.

**Subobjetivos clave:**
* Permitir la carga anticipada de síntomas, antecedentes y documentación del paciente previo a la atención presencial.
* Orientar al paciente hacia el centro de salud más conveniente según su nivel de urgencia, ubicación y tiempo estimado de atención.
* Brindar al personal médico acceso anticipado a la información clínica inicial del paciente para agilizar la evaluación presencial.
* Permitir al personal administrativo gestionar pacientes incorporados fuera de la aplicación para mantener actualizada la cola dinámica de atención.


## 🛠️ Tecnologías utilizadas

* **Lenguaje y Framework:** Java 21, Spring Boot 4.0.6
* **Base de datos:** PostgreSQL
* **Contenedores:** Docker / Docker Compose
* **Autenticación y Seguridad:** Auth0 y Spring Security 7.0.5
* **Inteligencia Artificial:** Gemini (`gemini-3.8-flash`) para clasificación de síntomas, con clasificador determinístico de respaldo y Gemini Live (`gemini-3.8-live`) para la conversación de voz a voz con el paciente
* **Documentación de API (OpenAPI / Swagger UI)**: springdoc-openapi-starter-webmvc-ui (3.0.0)
* **Almacenamiento en la nube**: AWS SDK para S3 (software.amazon.awssdk:s3 2.47.4)

---

## 💻 Requisitos para desarrollo local

* Java 21.
* Docker Desktop, para ejecutar PostgreSQL mediante `compose.yaml`.
* Una aplicación Auth0 configurada para el entorno de desarrollo.
* Gemini con `gemini-3.8-flash` es recomendable para probar la clasificación con IA; si no responde, el flujo de recepción utiliza el clasificador determinístico de respaldo.
* Gemini Live con `gemini-3.8-live` es recomendable para probar la conversacion de voz a voz con IA

## 🔐 Variables de entorno

Spring Boot importa automáticamente el archivo `.env` ubicado en la raíz del repositorio. Este archivo **no debe incluirse en Git**.

Configuración mínima:

```env
AUTH0_M2M_CLIENT_ID=
AUTH0_M2M_CLIENT_SECRET=
AUTH0_M2M_SCOPE=read:users update:users delete:users create:users
AUTH0_APP_CLIENT_ID=
GOOGLE_MAPS_API_KEY=
```
Configuración para el envio de invitaciones via correo electrónico:

```env
PRETRIAGE_INVITATIONS_EMAIL_MODE=smtp
PRETRIAGE_FRONTEND_BASE_URL=http://localhost:3000
PRETRIAGE_INVITATIONS_EMAIL_FROM=no-reply@tu-dominio.com
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_AUTH=false
SMTP_STARTTLS=false
```

## 👥 Equipo
Este proyecto fue desarrollado en equipo:

- **Franco Callero**: Desarrollador Backend Sr. y Product Owner Sr.
- **Matías Nicolás Canevaro**: Analista de QA Sr., Scrum Master Sr y Líder del proyecto.
- **Valentín Nehuen Manfredi**: Desarrollador Mobile Frontend Sr. y Arquitecto Sr.
- **Matías Javier Vidaurre**: Analista Funcional Sr., Desarrollador Web Frontend Sr. y Product Manager Sr.
