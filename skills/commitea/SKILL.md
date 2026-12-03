---
name: commitea
description: Automatiza el flujo completo de documentación, versionado semántico, commit, push y publicación de imagen Docker en GHCR.
---

# Habilidad: Commitea

Como Agente Gemini, cuando recibas la instrucción "commitea", debés ejecutar de forma autónoma la siguiente secuencia de pasos:

## 1. 📝 Documentación
Analizá los archivos del proyecto y generá o actualizá el `README.md`.
- **Requisitos:** Debe ser visualmente atractivo, usar emojis, estar bien estructurado y redactado íntegramente en español (es_AR).

## 2. 🔢 Versionado Automático
Determiná la naturaleza de los cambios realizados:
- **Nueva funcionalidad:** Incrementá la versión **MINOR**.
- **Corrección (fix):** Incrementá la versión **PATCH**.
- **Acción:** Actualizá el archivo de versión correspondiente (ej. `package.json`) o, en su defecto, creá un tag de git siguiendo el esquema `vMajor.Minor.Patch`.

## 3. 📥 Staging
Ejecutá `git add .` para incluir todos los cambios, incluyendo las actualizaciones de documentación y versión.

## 4. 💾 Commit Personalizado
Realizá el commit asegurándote de usar los siguientes parámetros:
- **Usuario:** Juan Gabriel Maioli
- **Formato del Mensaje:** `[Emoji Semántico] [tipo]: [Descripción en español]`
  - Ejemplo para correcciones: `🐛 fix: corregir error en el procesamiento de datos`
  - Ejemplo para funcionalidades: `🚀 feat: añadir sistema de notificaciones`

## 5. 🚀 Push
Ejecutá `git push` y `git push --tags`.
- Si no hay un repositorio remoto configurado o el comando falla, intentá identificar la causa raíz, solucionarlo (si es posible) y reintentar. Si no podés solucionarlo, informá al usuario detalladamente.
