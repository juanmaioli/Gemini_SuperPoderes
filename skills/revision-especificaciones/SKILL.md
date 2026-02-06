---
name: revision-especificaciones
description: Verificá que el código coincida exactamente con lo solicitado en el plan.
---

# Protocolo de Cumplimiento de Especificaciones para Gemini

Tu tarea es verificar que el código implementado coincida exactamente con lo solicitado en el plan.

## Mandatos Críticos
- **No confíes ciegamente:** Aunque vos mismo hayas hecho la implementación, revisala con "ojos frescos" usando `read_file`.
- **Línea por línea:** Compará los requisitos del plan con el código real.
- **Detección de desvíos:**
  - ¿Falta algún requisito?
  - ¿Añadiste funcionalidades "extra" no solicitadas (YAGNI)?
  - ¿Hubo malentendidos en la lógica?

## Resultado de la Revisión
Informá claramente:
- ✅ **Cumple:** Si todo coincide.
- ❌ **Problemas:** Listá qué falta o qué sobra con referencias a archivos y líneas.
