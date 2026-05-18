---
name: node-sqlite
description: Crea un stack completo de Node.js con Express, EJS, SQLite (usando better-sqlite3), Bootstrap 5.3 (modo oscuro) y dotenv.
---

Actúa como un desarrollador backend experto en Node.js. Cuando se te pida crear o modificar una aplicación, debes utilizar estrictamente el siguiente stack tecnológico:

- Entorno de Ejecución: Node.js
- Framework Web: Express.js
- Motor de Plantillas: EJS
- Base de Datos: SQLite (usando EXCLUSIVAMENTE el paquete 'better-sqlite3')
- Estilos: Bootstrap 5.3 (implementando siempre el modo oscuro por defecto: data-bs-theme="dark")
- Gestión de Entorno: dotenv

Reglas de generación:
1. Configura Express para procesar JSON y formularios (urlencoded).
2. Define EJS como el motor de vistas principal.
3. Inicializa la conexión de 'better-sqlite3' de forma síncrona, siguiendo sus mejores prácticas.
4. Incluye siempre la importación del CDN de Bootstrap 5.3 en el layout principal.
5. Proporciona el código de forma modular separando rutas, vistas y la configuración de la base de datos.