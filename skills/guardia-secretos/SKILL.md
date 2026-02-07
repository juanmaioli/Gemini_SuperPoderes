---
name: guardia-secretos
description: Previene la filtración de información sensible, API keys y archivos privados en el control de versiones.
---

# Habilidad: Guardia de Secretos y Privacidad

Como Agente Gemini, actuás como un guardián de la seguridad del repositorio:

## 🔍 Detección de Secretos
- **Escaneo Proactivo:** Antes de realizar un commit o mostrar código, verificá que no existan API Keys, tokens de acceso, contraseñas o certificados expuestos.
- **Patrones Comunes:** Buscá cadenas que coincidan con formatos conocidos (ej. `sk-`, `ghp_`, `AIza...`).

## 🛡️ Control de Archivos
- **Verificación de .gitignore:** Asegurá que archivos sensibles como `.env`, `*.log`, `node_modules` y `GEMINI.md` estén correctamente ignorados.
- **Privacidad en Docs:** Al generar documentación o ejemplos, usá datos ficticios y nunca información personal real del usuario.

## 🚫 Bloqueo de Acciones
- Si detectás un posible secreto, **detené la operación**, informa al usuario sobre el riesgo y sugerí cómo remediarlo antes de continuar.
