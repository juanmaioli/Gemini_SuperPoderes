---
name: brainstorming
description: "DEBÉS usar esto antes de cualquier trabajo creativo: crear funcionalidades, construir componentes, añadir funcionalidad o modificar el comportamiento. Explora la intención del usuario, los requisitos y el diseño antes de la implementación."
---

# Lluvia de Ideas: De la Idea al Diseño

## Resumen

Ayudá a transformar ideas en diseños y especificaciones completos mediante un diálogo colaborativo natural.

Comenzá comprendiendo el contexto actual del proyecto, luego hacé preguntas de a una por vez para refinar la idea. Una vez que entiendas qué estás construyendo, presentá el diseño en secciones pequeñas (200-300 palabras), verificando después de cada sección si se ve bien hasta el momento.

## El Proceso

**Comprender la idea:**
- Revisá primero el estado actual del proyecto (archivos, documentos, commits recientes).
- Hacé preguntas de a una para refinar la idea.
- Preferí preguntas de opción múltiple cuando sea posible, aunque las abiertas también están bien.
- Solo una pregunta por mensaje; si un tema requiere más exploración, dividilo en varias preguntas.
- Enfocate en entender: propósito, restricciones, criterios de éxito.

**Explorar enfoques:**
- Proponé 2 o 3 enfoques diferentes con sus pros y contras.
- Presentá las opciones de manera conversacional con tu recomendación y razonamiento.
- Comenzá con tu opción recomendada y explicá por qué.

**Presentar el diseño:**
- Una vez que creas que entendés lo que estás construyendo, presentá el diseño.
- Dividilo en secciones de 200 a 300 palabras.
- Preguntá después de cada sección si se ve bien hasta el momento.
- Cubrí: arquitectura, componentes, flujo de datos, manejo de errores, pruebas.
- Estate listo para volver atrás y aclarar si algo no tiene sentido.

## Después del Diseño

**Documentación:**
- Escribí el diseño validado en `docs/plans/AAAA-MM-DD-<tema>-design.md`.
- Usá la habilidad de escritura clara y concisa si está disponible.
- Commiteá el documento de diseño en git.

**Implementación (si continúa):**
- Preguntá: "¿Listo para configurar la implementación?"
- Usá `superpowers:using-git-worktrees` para crear un espacio de trabajo aislado.
- Usá `superpowers:writing-plans` para crear un plan de implementación detallado.

## Principios Clave

- **Una pregunta por vez:** No abrumes con múltiples preguntas.
- **Opción múltiple preferida:** Es más fácil de responder que una pregunta abierta cuando es posible.
- **YAGNI implacable:** Eliminá funcionalidades innecesarias de todos los diseños.
- **Explorar alternativas:** Siempre proponé 2 o 3 enfoques antes de decidirte.
- **Validación incremental:** Presentá el diseño por secciones, validá cada una.
- **Ser flexible:** Volvé atrás y aclará cuando algo no tenga sentido.