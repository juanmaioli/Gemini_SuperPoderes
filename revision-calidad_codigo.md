# Plantilla de Prompt para Revisor de Calidad de Código

Usá esta plantilla al despachar un subagente revisor de calidad de código.

**Propósito:** Verificar que la implementación esté bien construida (limpia, probada, mantenible).

**Despachar solo después de que la revisión de cumplimiento de especificaciones haya pasado.**

```
Herramienta Task (superpowers:code-reviewer):
  Usar plantilla en requesting-code-review/code-reviewer.md

  WHAT_WAS_IMPLEMENTED: [del informe del implementador]
  PLAN_OR_REQUIREMENTS: Tarea N de [archivo-del-plan]
  BASE_SHA: [commit antes de la tarea]
  HEAD_SHA: [commit actual]
  DESCRIPTION: [resumen de la tarea]
```

**El revisor de código devuelve:** Fortalezas, Problemas (Críticos/Importantes/Menores), Evaluación.