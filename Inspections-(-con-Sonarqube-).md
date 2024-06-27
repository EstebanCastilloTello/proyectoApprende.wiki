## Evaluación de Recomendaciones de SonarCloud

### hito-2-hu-4/.../node_modules/flatted/php/flatted.php
1. **Consistencia: Agregue una nueva línea al final de este archivo.**
   - **Severidad:** Menor (1min de esfuerzo)
   - **Comentario:** Aunque es una corrección menor, es buena práctica mantener la consistencia en el formato de los archivos.
   
2. **Consistencia: Elimine los espacios en blanco finales inútiles al final de esta línea.**
   - **Severidad:** Menor (1min de esfuerzo)
   - **Comentario:** Esta es otra buena práctica para mantener el código limpio.
   
3. **Intencionalidad: Agregue llaves alrededor de las declaraciones anidadas.**
   - **Severidad:** Crítico (2min de esfuerzo)
   - **Comentario:** Las llaves aumentan la claridad y evitan errores potenciales.
   
4. **Consistencia: Elimine esta etiqueta de cierre "?>".**
   - **Severidad:** Menor (2min de esfuerzo)
   - **Comentario:** En PHP, es una buena práctica omitir la etiqueta de cierre en archivos puramente PHP. 

### hito-2-hu-4/.../node_modules/flatted/python/flatted.py
1. **Consistencia: Utilice el operador opuesto ("no en") en su lugar.**
   - **Severidad:** Menor (2min de esfuerzo)
   - **Comentario:** Aunque es menor, usar operadores más claros mejora la legibilidad. 
   
2. **Intencionalidad: Especifique una clase de excepción para detectar o volver a generar la excepción.**
   - **Severidad:** Crítico (5min de esfuerzo)
   - **Comentario:** Especificar excepciones claras mejora la gestión de errores. 
   
3. **Intencionalidad: Cambie el nombre de esta variable; ensombrece una construcción.**
   - **Severidad:** Importante (5min de esfuerzo)
   - **Comentario:** Variables confusas pueden causar errores. 

### hito-2-hu-4/API_FORM/public/editForm.html
1. **Consistencia: Agregue una etiqueta <title> a esta página.**
   - **Severidad:** Importante (5min de esfuerzo)
   - **Comentario:** Afecta la experiencia del usuario y SEO. 
   
2. **Intencionalidad: Agregue un atributo 'onKeyPress|onKeyDown|onKeyUp' a esta etiqueta <select>.**
   - **Severidad:** Menor (5min de esfuerzo)
   - **Comentario:** Mejora la accesibilidad. 

### hito-2-hu-4/API_FORM/public/form.html
1. **Consistencia: Agregue una etiqueta <title> a esta página.**
   - **Severidad:** Importante (5min de esfuerzo)
   - **Comentario:** Similar al punto anterior, es importante corregirlo.
   
2. **Intencionalidad: Agregue un atributo 'onKeyPress|onKeyDown|onKeyUp' a esta etiqueta <select>.**
   - **Severidad:** Menor (5min de esfuerzo)
   - **Comentario:** Mejora la accesibilidad. 

### hito-2-hu-4/API_FORM/public/home.html
1. **Consistencia: Inserte una declaración <!DOCTYPE> antes de esta etiqueta <html>.**
   - **Severidad:** Importante (5min de esfuerzo)
   - **Comentario:** Asegura la correcta interpretación del documento. 

### hito-2-hu-4/API_FORM/src/controllers/FormController.js
1. **Consistencia: La declaración 'If' no debería ser la única declaración en el bloque 'else'.**
   - **Severidad:** Importante (5min de esfuerzo)
   - **Comentario:** Mejora la claridad y la mantenibilidad. 

### pruebas/test_hu4.py
1. **Intencionalidad: Considere usar "assertIn" en su lugar.**
   - **Severidad:** Menor (1min de esfuerzo)
   - **Comentario:** Usar aserciones más específicas mejora la claridad de las pruebas. 

### Resumen

**Correcciones recomendadas (importantes y críticas):**
- Agregar llaves en declaraciones anidadas (PHP).
- Eliminar etiqueta de cierre "?>" (PHP).
- Especificar clases de excepción (Python).
- Cambiar nombres de variables que ensombrecen construcciones (Python).
- Agregar etiquetas <title> en páginas HTML (editForm.html, form.html).
- Agregar declaración <!DOCTYPE> en home.html.
- No tener 'If' como única declaración en 'else' (FormController.js).

**Correcciones menos importantes pero recomendadas:**
- Agregar una nueva línea al final del archivo (PHP).
- Eliminar espacios en blanco finales (PHP).
- Utilizar operador opuesto "no en" (Python).
- Agregar atributos 'onKeyPress|onKeyDown|onKeyUp' (HTML).
- Usar "assertIn" en pruebas (Python).

**Correcciones que pueden ser ignoradas:**
- Ninguna de las recomendaciones parece completamente innecesaria, todas tienen justificación y son rápidas de implementar.

## Documentación de Resultados de Inspección

### Issue 1: Insertar una Declaración <!DOCTYPE>
**Archivo:** `hito-2-hu-4/API_FORM/public/home.html`

#### Descripción:
Se recomienda insertar una declaración `<!DOCTYPE>` antes de la etiqueta `<html>`. La declaración `<!DOCTYPE>` le dice al navegador web qué versión (X)HTML se está utilizando en la página y, por lo tanto, cómo interpretar los distintos elementos. Los validadores también confían en él para saber qué reglas hacer cumplir. Siempre debe preceder a la etiqueta `<html>`.

#### Severidad:
**Importante** (5 minutos de esfuerzo)

#### Screenshot:
![image](https://github.com/EstebanCastilloTello/proyectoApprende/assets/72235037/4b1cfc3d-ec8f-4abf-942b-7bc11387547c)

---

### Issue 2: Agregar Llaves Alrededor de Declaraciones Anidadas
**Archivo:** `hito-2-hu-4/.../node_modules/flatted/php/flatted.php`

#### Descripción:
Se recomienda agregar llaves alrededor de las declaraciones anidadas. Las llaves aumentan la claridad del código y evitan errores potenciales que pueden surgir por la falta de llaves en estructuras condicionales complejas. Es una práctica importante para mantener la legibilidad y la mantenibilidad del código.

#### Severidad:
**Crítico** (2 minutos de esfuerzo)

#### Screenshot:

![image](https://github.com/EstebanCastilloTello/proyectoApprende/assets/72235037/f0583a0f-e384-4147-9846-bfa5b09735e1)

