## Cronograma de Ceremonias y Planificación (Sprint 2)

### FASE I: Refactorización y Línea Base
* **Fecha:** Martes 19/05/2026 | **Horario:** 16:30 a 18:30 hs
* **Formato:** Virtual por Meet | **Participantes:** Todo el equipo.

#### Resumen de la sesión
Durante este primer encuentro, el equipo ejecutó una etapa de refactorización técnica orientada a alinear el código con los estándares más actuales de Angular 21. Aprovechamos la jornada para realizar una auditoría de buenas prácticas, eliminando elementos que, si bien fueron funcionales en la etapa de desarrollo inicial, ya no se alinean con la arquitectura robusta y modular exigida para el despliegue final (como la remoción de CommonModule y la transición total hacia el esquema Standalone).

#### Asignación de actividades
* **Dario Bosque:** Depuración de código, reemplazo de sintaxis anterior por la estructura nativa de Angular 21 en vistas de Login/Dashboard y adecuación a componentes Standalone (`plant-form.ts`, `Plant-List`, `User-form`, `User-list` y `Sidebar`). Carga inicial del backlog en GitHub Issues.
* **Florencia Lorenzati:** Estructuración del directorio de recursos estáticos (`public/assets`) y refactorización técnica de la galería de fichas para adecuarla al estándar actual de Angular 21. Desarrollo del crud de usuarios en `views.py`.
* **Carlos Balbastro:** Maquetado lógico del componente `Register` (exclusivo para docentes) e implementación del control de flujo condicional con la nueva directiva `@if` de Angular 21 en el Dashboard.
* **Eric Heredia:** Refinamiento y tipado estricto en TypeScript para las capturas de datos del formulario de contacto.
* **Ignacio Bentivoglio:** Integración del Favicon institucional, limpieza general de comentarios en el backend y desarrollo del CRUD de usuarios en `views.py`.

---

### FASE II: Distribución y Alineación de Integración
* **Fecha:** Miércoles 27/05/2026 | **Horario:** 16:30 a 18:30 hs
* **Formato:** Virtual por Meet | **Participantes:** Todo el equipo.

#### Resumen de la sesión
Con los requerimientos oficiales de la Evidencia Integradora 3 consolidados, se desglosaron las tareas para esta nueva entrega, se definieron las estrategias de consumo asincrónico mediante `HttpClient`, la gestión de seguridad y el procesamiento de formularios reactivos, y se distribuyeron los roles y divisiones de las tareas.

#### Asignación de actividades
* **Implementación de servicios asincrónicos con HttpClient y manejo global de errores HTTP** (**Todos**).
* **Registro:** (**Carlos** e **Ignacio**).
* **Login:** (**Kiara**, **Carlos** e **Ignacio**).
* **Módulo de Contacto e Interacciones:** (**Eric**).
* **Dashboard Administrador:** (**Dario**).
* **Dashboard Docente:** (**Florencia**).
* **Galería de Fichas:** (**Florencia**).
* **Servicio Flora, Formulario y Lista de plantas** (**Ignacio**).
* **Documentación:** (**Todos**)
* **Actualizar Wiki:** (**Todos**).
* **Actualizar README:** (**Ignacio**).
* **Maquetación del póster** (**Carlos**).

## SPRINT REVIEW (REVISIÓN DEL SPRINT)
- **Fecha de Reunión:** 
- **Objetivo de la sesión:** Evaluar el estado del incremento funcional de la iteración y verificar el nivel de cumplimiento de los objetivos técnicos y de diseño del proyecto.

### Análisis del Incremento y Adaptación del Producto:
1. **Frontend:** 
2. **Backend e Integración:** 
3. **Tratamiento de las Observaciones del Sprint 1:** En concordancia con los procesos de mejora continua del equipo se procesaron las devoluciones del ciclo anterior de la siguiente manera: Se corrigieron las rutas en `app.routes.ts` removiendo la redirección redundante del path vacío. Se depuraron líneas de código comentadas y estilos CSS repetidos en títulos. 

## SPRINT RETROSPECTIVE (RETROSPECTIVA DEL SPRINT)
- **Fecha de Reunión:** 

### 1. ¿Qué salió bien durante este sprint?

### 2. ¿Qué obstáculos encontramos o qué salió mal?

### 3. Acciones de mejora y compromisos para el Sprint 3: