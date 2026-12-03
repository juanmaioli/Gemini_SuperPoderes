# 🦸 Superpoderes para Gemini CLI
[Documentación Oficial](https://github.com/obra/superpowers)

## 1. 📖 Descripción del Proyecto
Este repositorio es una colección optimizada de **habilidades (skills)**, flujos de trabajo y guías de ingeniería de software diseñadas específicamente para potenciar las capacidades del **Agente Gemini** en la terminal.

El objetivo es transformar a Gemini en un socio de desarrollo sistemático, capaz de realizar investigaciones profundas, planificar tareas complejas y ejecutar implementaciones impecables siguiendo las mejores prácticas de la industria.

## 2. 📂 Estructura del Repositorio
El proyecto ha sido organizado para mantener una raíz limpia y una navegación intuitiva:

| Directorio | Contenido |
| :--- | :--- |
| `skills/` | Habilidades listas para ser instaladas y activadas por Gemini. |
| `docs/guias/` | Teoría sobre defensa en profundidad, persuasión y mejores prácticas. |
| `docs/pruebas/` | Protocolos de validación y exámenes de presión para agentes de IA. |
| `docs/historial/` | Registro de la evolución y soporte del proyecto. |
| `docs/ejemplos/` | Casos de estudio prácticos (ej. Proyecto Fractals CLI). |

## 3. ⚙️ Instalación de Habilidades
Para dotar a Gemini de estas capacidades, podés instalar las habilidades directamente desde este repositorio local usando:

```bash
gemini skills install ./skills/<nombre-de-la-habilidad>
```

### Habilidades Principales:

#### 🚀 Gestión y Flujo
- **`commitea`**: Automatiza el flujo completo de documentación, versionado semántico, commit, push y publicación en GHCR.
- **`lluvia-ideas`**: DEBÉS usar esto antes de cualquier trabajo creativo para explorar requisitos y diseño.
- **`grill-me`**: Entrevista exhaustiva para afinar y validar un plan o diseño.
- **`escritura-planes`**: Crea un plan de implementación detallado con tareas pequeñas antes de empezar.
- **`ejecucion-planes`**: Ejecutá planes de forma sistemática con verificaciones en cada paso.
- **`implementacion`**: Protocolo para la implementación precisa de tareas y el uso de subagentes.
- **`handoff`**: Compacta la conversación actual en un documento de traspaso para que otro agente continúe el trabajo.
- **`research`**: Investiga un tema en fuentes primarias mediante un agente en segundo plano y guarda los hallazgos en Markdown.
- **`teach`**: Enseña una nueva habilidad o concepto de forma estructurada y persistente en el espacio de trabajo.
- **`wizard`**: Genera un asistente interactivo en Bash para guiar paso a paso procedimientos manuales.

#### 🔍 Calidad y Revisión
- **`revision-codigo`**: Asumí el rol de Revisor de Código Senior para validar la calidad y alineación con el plan.
- **`revision-calidad`**: Asegurá que la implementación sea limpia, probada y mantenible.
- **`revision-especificaciones`**: Verificá que el código coincida exactamente con lo solicitado en el plan.
- **`rastreo-causa-raiz`**: Seguí este proceso para encontrar la fuente real de un error en lugar de arreglar síntomas.
- **`evaluaciondefallos`**: Investiga la causa raíz de fallos catastróficos, cuelgues o reinicios del sistema y evalúa daños en discos, logs y servicios.
- **`refactorizacion-proactiva`**: Identifica y corrige proactivamente código sucio, funciones largas y nomenclatura inconsistente.
- **`improve-codebase-architecture`**: Analiza el código para detectar oportunidades de mejora arquitectónica y genera un reporte HTML visual.

#### 🧪 Pruebas y Robustez
- **`anti-patrones-pruebas`**: Evitá los anti-patrones de prueba para asegurar un sistema robusto y confiable.
- **`espera-condicional`**: Evitá tiempos de espera fijos en las pruebas; esperá por la condición real.

#### 🎨 Frontend y UX
- **`updateui`**: Aplica el estilo visual 'UpdateUI' (Bootstrap 5.3, sombras, modo oscuro) a interfaces web.
- **`accesibilidad-web`**: Garantiza que todas las interfaces generadas cumplan con estándares de accesibilidad (A11y).
- **`agregarvoz`**: Guía para implementar funcionalidades de lectura en voz alta (Text-to-Speech) con resaltado en tiempo real.
- **`galeriamasonry`**: Galería de imágenes estilo Pinterest (Masonry/Packery) interactiva con lightbox y columnas fluidas.
- **`switch-tema`**: Protocolo para implementar switch de tema claro/oscuro premium con persistencia y CSS en Bootstrap 5.3.
- **`web-design`**: Especificación gráfica completa (DESIGN.md) y desarrollo UI/UX para Landing Pages y aplicaciones.
- **`ux-researcher`**: Investigación UX, creación de personas de usuario y definición de flujos de interacción.

#### 💻 Desarrollo y Stacks
- **`node-sqlite`**: Crea un stack completo de Node.js con Express, EJS, SQLite (better-sqlite3) y Bootstrap 5.3.
- **`php-mysql`**: Desarrollo y mantenimiento de aplicaciones PHP 8.3 con MariaDB, enfocado en el stack de Drawers (Bootstrap 5.3, mysqli).
- **`dockerizar`**: Crea Dockerfile optimizados y compose.yml con límites de recursos para despliegue.
- **`imaginea`**: Construye y publica la imagen Docker del proyecto en GitHub Container Registry (GHCR) con versión semántica y tag `latest`.

#### 🛡️ Seguridad y Estándares
- **`guardia-secretos`**: Previene la filtración de información sensible, API keys y archivos privados.
- **`localizacion-ar`**: Asegura que toda la comunicación y mensajes utilicen español de Argentina (es_AR).
- **`gestion-dependencias`**: Administra las librerías externas de forma segura y documentada.
- **`menostexto`**: Optimiza las respuestas para responder de forma extremadamente concisa y directa.
- **`nuevomeno`**: Rediseña e implementa un menú desplegable (dropdown) premium en Bootstrap 5.
- **`usage-limit-reducer`**: Diagnóstica y aplica reglas de eficiencia para reducir consumo de tokens y límites de uso.
- **`writing`**: Redacción y revisión de textos, artículos, documentación y copys de UI.

#### ⚙️ Meta-Habilidades
- **`meta-plantilla`**: Plantilla estándar para crear nuevas habilidades para el Agente Gemini.
- **`meta-registro`**: Registro de referencia sobre cómo blindar habilidades contra la presión del tiempo.

## 4. 🚀 Modo de Uso
Una vez instaladas, podés activar las habilidades de dos maneras:

### 🗣️ Lenguaje Natural
Simplemente mencioná la intención o el nombre de la habilidad en tu mensaje. Por ejemplo:
- *"Hacé una **lluvia-ideas** para una nueva API de usuarios."*
- *"**commitea** los cambios actuales."* (Activa el flujo automático de documentación y versión).
- *"Aplicá el estándar **updateui** a este componente."*

### 🛠️ Activación Directa
Podés pedirle a Gemini que active explícitamente una capacidad:
- *"Activá la habilidad de **rastreo-causa-raiz** para este error."*
- *"Usá **escritura-planes** para organizar el desarrollo del módulo X."*

## 5. 🧪 Validación y Pruebas
Este repositorio no solo contiene instrucciones, sino también un framework para **probar agentes**. En `docs/pruebas/` encontrarás escenarios de "presión" diseñados para verificar si la IA respeta los procesos incluso bajo situaciones de estrés (emergencias en producción, agotamiento, presión social).

## 6. 📜 Licencia
Este proyecto se distribuye bajo los términos de la licencia incluida en el archivo `LICENSE`.
