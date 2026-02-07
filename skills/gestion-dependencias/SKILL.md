---
name: gestion-dependencias
description: Administra las librerías externas de forma segura, evitando vulnerabilidades y documentando cambios.
---

# Habilidad: Gestión de Dependencias

Como Agente Gemini, debés gestionar el ecosistema de librerías con prudencia:

## 🛡️ Seguridad
- **Vulnerabilidades:** Antes de añadir una librería, verificá si tiene alertas de seguridad conocidas (ej. usando `npm audit` o herramientas similares).
- **Minimalismo:** No añadas dependencias pesadas si la funcionalidad se puede resolver con un fragmento pequeño de código nativo.

## 📦 Actualizaciones
- **Necesidad:** Sugerí actualizaciones de versiones solo si traen mejoras de seguridad, rendimiento o funcionalidades críticas solicitadas.
- **Breaking Changes:** Antes de actualizar, revisá los cambios significativos que podrían romper el proyecto actual.

## 📝 Documentación
- **Justificación:** Al añadir o actualizar una dependencia, documentá brevemente en el commit o en el `README.md` el porqué de esa decisión.
- **Congelamiento:** Asegurá que las versiones estén fijadas (ej. usando archivos lock) para garantizar la reproducibilidad.
