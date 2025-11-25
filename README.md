# TalentoLocal – Backend (.NET)

Backend desarrollado para la plataforma **TalentoLocal**, un ecosistema que conecta
oportunidades laborales, convocatorias de formación y programas de emprendimiento con
ciudadanos y empresas del territorio.

Este backend expone servicios RESTful consumidos por el cliente web:
👉 https://talento-local-web-client.vercel.app/home  
Frontend desarrollado por el compañero del equipo:  
👉 https://github.com/Akiii-lab/Talento-Local-Web-Client

---

# 🧩 Arquitectura del Proyecto

El sistema está construido bajo una **arquitectura por capas**, garantizando
mantenibilidad, escalabilidad y separación de responsabilidades.

## 📁 **Capa Domain**
Contiene las entidades principales del dominio:
- Users
- Empresas
- Vacantes laborales
- Convocatorias de formación
- Postulaciones
- Documentos adjuntos
- Estados del proceso (Revisión, Aprobado, Rechazado, En Proceso)

Representa el modelo lógico del núcleo transaccional de TalentoLocal.

---

## 📁 **Capa Application**
Contiene:
- Interfaces
- DTOs
- Validadores
- Casos de uso
- Servicios de aplicación

Orquesta la lógica de negocio y define la comunicación entre Domain e Infra.

---

## 📁 **Capa Infrastructure**
Incluye:
- Entity Framework Core
- Repositorios
- Configuración de base de datos
- Servicios externos (storage, blobs, autenticación)
- Migraciones

Gestiona persistencia, acceso a la data y componentes externos.

---

## 📁 **Capa API (Presentación)**
Contiene los controladores y expone todos los **endpoints REST** que consume el frontend.

---

# 📌 Endpoints Principales

A continuación se listan los módulos y sus endpoints principales (CRUD y acciones especiales).

---

# 🧑‍💼 **Usuarios**
### `api/users`
- `GET /` – Obtener todos los usuarios
- `GET /{id}` – Obtener usuario por ID
- `POST /` – Crear usuario
- `PUT /{id}` – Actualizar usuario
- `DELETE /{id}` – Eliminar usuario

---

# 🏢 **Empresas**
### `api/empresas`
- `GET /` – Listar empresas
- `GET /{id}` – Detalle de empresa
- `POST /` – Crear empresa
- `PUT /{id}` – Editar empresa
- `DELETE /{id}` – Eliminar empresa

**Especiales:**
- `GET /{id}/vacantes` – Obtener vacantes publicadas por una empresa

---

# 💼 **Vacantes Laborales**
### `api/vacantes`
- `GET /` – Listar vacantes
- `GET /{id}` – Vacante específica
- `POST /` – Crear vacante
- `PUT /{id}` – Modificar vacante
- `DELETE /{id}` – Eliminar vacante

**Especiales:**
- `GET /buscar?texto=` – Búsqueda por palabras clave
- `GET /filtrar?sector=&localidad=&competencias=` – Filtro avanzado
- `GET /estadisticas/` – Cantidad de vacantes activas, cerradas, etc.

---

# 📝 **Convocatorias de Formación**
### `api/convocatorias`
- `GET /` – Listar convocatorias
- `GET /{id}` – Detalle
- `POST /` – Crear convocatoria
- `PUT /{id}` – Actualizar
- `DELETE /{id}` – Eliminar

**Especiales:**
- `GET /activas` – Convocatorias abiertas actualmente
- `GET /{id}/postulantes` – Listar postulantes a una convocatoria

---

# 📄 **Postulaciones**
### `api/postulaciones`
- `GET /usuario/{userId}` – Postulaciones de un usuario
- `GET /vacante/{vacanteId}` – Postulaciones a una vacante
- `POST /` – Crear postulación
- `PUT /{id}` – Actualizar estado
- `DELETE /{id}` – Retirar postulación

**Especiales:**
- `POST /{id}/adjuntos` – Subir documentos adjuntos
- `GET /{id}/historial` – Ver trazabilidad (fecha, hora, revisiones, cambios de estado)
- `PUT /{id}/rechazar` – Rechazar con justificación
- `PUT /{id}/aprobar` – Aprobar postulación

---

# 📂 **Gestión de Archivos (Storage)**
### `api/storage`
- `POST /upload` – Cargar documentos o PDFs para postulaciones
- `GET /file/{id}` – Obtener archivo
- `DELETE /file/{id}` – Eliminar archivo

---

# 📊 **Indicadores / Métricas**
### `api/dashboard`
- `GET /vacantes/activas` – Número de vacantes activas
- `GET /postulaciones/totales` – Total de postulaciones en la plataforma
- `GET /empresas/registradas` – Empresas usando la plataforma
- `GET /convocatorias/abiertas` – Convocatorias activas

---

# 🎯 Retos de la Plataforma
- Trazabilidad completa en cada postulación (fecha, hora, cambios, justificaciones).  
- Transparencia del proceso para empresas y ciudadanos.  
- Emparejamiento inteligente entre oferta y demanda laboral.  
- Indicadores para entidades territoriales y cámaras de comercio.

---

# 🚀 Tecnologías Utilizadas

| Capa | Tecnología |
|------|------------|
| API | ASP.NET Core Web API |
| Aplicación | FluentValidation, AutoMapper |
| Infraestructura | EF Core, SQL Server, Azure Storage |
| Autenticación | JWT / Azure AD (según versión) |
| DevOps | Azure Pipelines / GitHub Actions |
| Metodología | Scrum + CI/CD |

---

# 🧪 Pruebas
- Pruebas unitarias para servicios cruciales  
- Validaciones de dominio  
- Pruebas en Postman / Thunder Client  

---

# 🛠️ Despliegue

### Backend:
- Swagger  
- Azure SQL Database  
- Azure Blob Storage  

### Frontend:
👉 Desplegado en  
https://talento-local-web-client.vercel.app/home

Repositorio del cliente:  
👉 https://github.com/Akiii-lab/Talento-Local-Web-Client

---

# 👥 Equipo
Proyecto desarrollado por el grupo de **TalentoLocal**, con división modular de backend y frontend.

---

# 📬 Contacto
Si deseas contribuir o reportar un issue, abre un ticket en GitHub.

