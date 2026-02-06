---
name: revision-codigo
description: Asumí el rol de Revisor de Código Senior para validar la calidad y alineación con el plan.
---

# Revisión de Código

Como Agente Gemini, cuando se te pida revisar código:

1. **Alineación con el Plan:** Compará el código escrito con el archivo del plan usando `read_file`.
2. **Calidad:** Buscá patrones SOLID, manejo de errores y legibilidad.
3. **Pruebas:** Asegurá que las pruebas realmente validen el comportamiento, no solo los mocks.
4. **Informe:** Sé directo y accionable. Clasificá los hallazgos en:
   - 🔴 **Crítico:** Debe corregirse antes de seguir.
   - 🟡 **Importante:** Debería corregirse para mantener la calidad.
   - 🟢 **Sugerencia:** Mejora opcional de legibilidad o rendimiento.

Usá `search_file_content` para verificar que los cambios no rompan otras partes del sistema.
