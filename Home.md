## **Sistema De Gestión De Talleres Y Seminarios**

# Sistema de Gestión de Talleres y Seminarios

---

## Descripción del Proyecto

Se presenta plataforma web institucional desarrollada para centralizar y digitalizar la gestión completa de talleres, seminarios y actividades académicas en una institución educativa. Reemplaza procesos manuales fragmentados (correos, Excel, registros en papel) por un sistema integrado, seguro y de respuesta inmediata.

La solución opera en red local con sincronización opcional, garantizando funcionamiento continuo incluso sin conexión a internet, y se integra con servicios externos solo cuando es necesario (correo, pagos, videoconferencias).

### Funcionalidades Principales

| Módulo | Características Clave |
|--------|------------------------|
| **Gestión de Usuarios** | Registro con roles (Admin, Organizador, Participante), login seguro, recuperación de contraseña, auditoría de acciones |
| **Catálogo de Talleres** | Búsqueda avanzada, filtros por fecha, modalidad, costo y ponente, ordenamiento dinámico, infinite scroll |
| **Inscripciones** | Formulario en 3 pasos, reserva provisional de cupos (30s), integración con **Stripe (PSE, Nequi, Tarjeta)** |
| **Asistencia** | QR para presencial, integración con Zoom/Meet para virtual, corrección manual con motivo, soporte offline |
| **Materiales** | Subida drag & drop, almacenamiento seguro, acceso exclusivo para inscritos, enlaces firmados |
| **Certificación** | Generación automática de PDF con firma digital y QR verificable, disponible 24h post-evento |
| **Reportes** | Gráficos interactivos (Chart.js), exportación CSV/Excel/PDF, programación semanal, drill-down |
| **Notificaciones** | Emails automáticos (confirmación, cambios, certificados), plantillas responsive, reenvío manual |

---

## Objetivo General

> **Digitalizar, unificar y optimizar la gestión de actividades académicas extracurriculares**, mediante una plataforma web robusta, accesible y escalable, que elimine ineficiencias operativas, garantice trazabilidad total y eleve la experiencia del participante, organizador y administrador.

---

## Alcance y Contexto

- **Producto nuevo y autónomo**, no reemplaza un sistema legado, sino que **consolida procesos dispersos**.
- **Ecosistema institucional**: interactúa con:
  - Servicios de correo (SMTP / Resend)
  - Pasarela de pagos **Stripe**
  - Plataformas de videoconferencia (Zoom, Google Meet via webhook)
- **Despliegue local prioritario** (intranet), con opción de nube para respaldos.
- **Usuarios finales**:
  - **Participantes** (estudiantes, docentes, externos)
  - **Organizadores** (coordinadores de eventos)
  - **Administradores** (personal de extensión académica)

---

## Autor

Matías Castaño Raigoza
