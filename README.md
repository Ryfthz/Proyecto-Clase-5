# Proyecto · Clase 5: Respuestas basadas en el manual (Distribuidora Valle Verde)

**Rol:** Rosa (Operaciones)  
**Tema:** RAG, modelos y alucinaciones  
**Material del caso:** Manual de Procesos de Operaciones, versión 3.2 (documento ficticio)

## ¿De qué trata este proyecto?
Rosa necesita contestar las dudas de quienes entran a la bodega sin que el asistente invente respuestas. Se probó si el asistente puede responder usando el manual como única fuente y se contrastaron sus respuestas con las secciones y páginas correspondientes.

## Proceso seguido
1. **Instruir:** Escribir un prompt que exija usar solo el manual, citar sección y página, y decir cuando un dato no aparece.
2. **Preguntar:** Hacer tres preguntas de un nuevo ingreso sobre plazos y pasos concretos.
3. **Controlar:** Hacer una pregunta que el manual no contesta.
4. **Revisar:** Contrastar las respuestas con el manual y detectar contradicciones.

## Archivo incluido
* `Proyecto_Clase5_Valle_Verde_Rosa.docx`: prompt, tres preguntas con su comprobación, pregunta de control y revisión final.

## Hallazgos
* El plazo para reportar un producto dañado aparece como 24 horas en la sección 6.2 y como 48 en la sección 11. Se toma 48, porque manda el control de cambios.
* La captura de entrada se asigna al recibidor (sección 1.2) y al auxiliar de inventarios (Anexo F).
* El manual no indica el rango de temperatura para almacenar en cámara fría.
