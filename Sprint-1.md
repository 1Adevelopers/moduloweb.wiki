## Fecha del Sprint 1: 07 al 11 de mayo de 2026

## Sprint Planning
- **Horario:** 16:00 a 18:00 
- **Día:** Martes 05/05
- **Duración:** 2 hora 
- **Formato:** virtual por Meet.

## Participantes
- BALBASTRO Carlos Eduardo  
- BENTIVOGLIO Ignacio Martín  
- BOSQUE Ruben Dario  
- FERNANDEZ Kiara  
- HEREDIA Eric Victor Hugo  
- LORENZATI María Florencia 

### Resumen de la reunión
## Actividades realizadas

- Revisión del feedback de docentes sobre la Evidencia 1 y definición de correcciones prioritarias, análisis y distribución de requisitos para nueva evidencia.

### 1. Revisión de la consigna:
- Se definió alcance de MVP a una página informativa con fichas sobre especies de plantas nativas de Córdoba. Los juegos y demás funcionalidades están planeadas para etapas posteriores.

### 2. División de tareas:
- Rehacer el modelo inicial y el endpoint de prueba con APIView: **Florencia** e **Ignacio**
- Trabajar en el dashboard de Administrador y Docente (UML): **Dario** y **Carlos**
- Trabajar en unificar los estilos visuales ya realizados de la página (home / quienes somos / contacto): **Florencia** - **Ignacio**
- Implementar formularios reactivos: **Kiara** y **Dario**
- Crear endpoints para operaciones CRUD: **Eric**
- Crear modelos según DER: **Eric**
- Optimizar imágenes recolectadas y convertirlas a .webp: **Carlos**
- Creación y redacción de Wiki: **Florencia** e **Ignacio**
- Criterios de aceptación a requerimientos no funcionales: **Eric** - **Ignacio** -  **Florencia** 
- Revisar y rehacer los Requisitos Funcionales (RF) y No Funcionales (RNF): **Eric** - **Florencia** - **Ignacio**
- DER y ML: **Todos**
- Redactar documento desde guía modelo: **Todos**
- Cargar la Historias de Usuarios en la sección Issues: **Dario** 



## Sprint Backlog
### Tareas Sprint 1
- Aplicar data binding y control de flujo
- Definir componentes principales de la aplicación
- Sistema de ruteo centralizado
- Implementar al menos 1 formulario reactivo
- Creación de Dashboards
- Diagrama Entidad Relación y Modelo Relacional
- Script Base de Datos
- Crear endpoints para operaciones CRUD
- Códigos de http (200, 201, 204, 400, 404)
- Redactar documento con **Guia modelo**


## REGISTRO DE DAILYS

### Ignacio Martín Bentivoglio

| Día / Fecha        | Tarea                                                                 |
|--------------------|----------------------------------------------------------------------|
| 27/04 - 28/04      | Análisis de sitios de flora nativa (UX/UI, contenido). Ejemplo: *Guía de Plantas Nativas - LA NACIÓN*. |
| 01/05              | Colaboración en la redacción de textos educativos adaptados a niños. |
| 03/05              | Diseño de logotipo: boceto inicial y presentación de marca. |
| 05/05              | Reunión con el equipo. |
| 06/05              | **Backend - corrección Ev.1**: Rehacer modelo inicial y endpoint de prueba con APIView y Response de DRF. <br> Corrección de evidencia anterior (clase especie + clase categoría + objeto). <br> Creación de serializadores basados en modelos. <br> Reemplazo de `render` y `@api_view` por clase APIView en Especie. |
| 07/05              | **Wiki**: <br> Sprint 0: creación de plantilla para sprints. <br> Sprint 1: documentación (fecha, sprint planning, resumen de reunión, actividades, backlog, tareas). <br> Documentación Actividad 3: elevator pitch, alcance del proyecto, fases futuras. |
| 08/05              | **feature/style**: renovación de estilo en navbar. |
| 09/05              | **feature/style**: <br> Creación de rama `feature/style` para unificación de estilos. <br> Modificación visual de Login y página “En proceso”. <br> Unificación de estilos en todas las páginas. <br> **feature/galeriafichas**: rama creada desde `develop` para galería de fichas. <br> Creación de **componente** galería fichas y ruteo. <br> Documentación Actividad 3: requerimientos funcionales y no funcionales. |
| 10/05              | **feature/galeriafichas**: <br> Funcionalidad en cards: al hacer clic muestran información. <br> Merge branch `develop` → `feature/galeriafichas`. <br> **docs**: subida de diagrama de clases. <br> Creación en wiki de sección “Ceremonias de Scrum”. |




### Florencia Lorenzati

| Día / Fecha        | Tarea                                                                 |
|--------------------|----------------------------------------------------------------------|
| 22/04 - 24/04      | Se recolectaron imágenes de árboles nativos con licencia CC0 en drive compartido de recursos. |
| 24/04 - 26/04      | Búsqueda de información principal y bibliografía sobre plantas nativas y flora autóctona. |
| 27/04 - 28/04      | Análisis de sitios de flora nativa (UX/UI, contenido, etc). Se crea plantilla para analizar sitios. Investigué Kahoot!. |
| 01/05              | Colaboración en redacción de textos educativos adaptados a niños. Creación de plantilla para recolectar información de especie. Definición de wireframes iniciales y diseño en Figma. |
| 05/05              | Reunión con el equipo. |
| 06/05              | **Backend - corrección Ev.1**: Rehacer modelo inicial y endpoint de prueba con APIView y Response de DRF. <br> Creación de rama `fix/modelo-clases-endpoint-apiview`. <br> Corrección modelo de clases especie, adición de `categoriaespecie`, ruta `especies`, modificación objeto especie en JSON y carga de datos iniciales. |
| 07/05              | Creación de la wiki: Home (Bienvenida, profesores, equipo, uso básico). Documentación Actividad 3: Carátula, contexto, problema, pain points, justificación, alcance (in-scope / out-scope / responsabilidades). |
| 09/05              | Unificación de variables globales (colores, tipografías, botones). Modificación estilo visual de Home. Documentación Actividad 3: pulido de requerimientos funcionales y no funcionales. |
| 10/05              | `feature/style`: maquetado de galería de fichas. <br> Se agrega carpeta `assets` dentro de `src` con fotos de plantas. <br> Modificación estilo de sidebar en dashboard, corrección de `approutes`, modificación botón header para redirigir a galería de fichas. <br> Creación de rama `docs` y subida del diagrama entidad-relación. <br> Colaboración en redacción de ceremonias y documentación del proyecto. <br> Creación pestaña documentación y enlaces en wiki. <br> Documentación Actividad 3: índice y bibliografía. |
| 11/05              | Colaboración en documentación del proyecto: pulido de criterios de aceptación. En wiki: requerimientos funcionales y no funcionales, historias de usuario con criterios de aceptación. Revisión general del proyecto. |
| 12/05              | Se modifica nombre de carpeta de imágenes a `public` y se cambian rutas. feat: se arma crud con apiview y configura las rutas de la app de fichas. Se crea la rama feature/formulariohome y se realiza formulario reactivo en la sección Home.|
