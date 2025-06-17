# Playbook de Cursor 🧑‍💻

> Guía metodológica para el equipo: cómo estandarizar el uso de Cursor y otros agentes de código.

---

## Índice

1. Enfoque general y filosofía de uso
2. Flujo metodológico recomendado
3. Modos de operación: Manual vs Agente
4. Uso de Cursor Rules
5. Uso de @Web para búsquedas online
6. Uso de imágenes como contexto
7. Roles y expectativas del desarrollador
8. Buenas prácticas de iteración

---

## 1 – Enfoque general y filosofía de uso

* Cursor (o cualquier agente de código) es un asistente que razona a partir del contexto que le damos.
* Pensalo como un nuevo miembro del equipo: si querés que resuelva algo correctamente, necesitás explicarle **qué querés lograr, por qué, cómo te gustaría que lo implemente** y darle **referencias claras**.
* Cuanto más específico y detallado seas en el objetivo, los pasos deseados y las referencias técnicas (archivos, estilos, convenciones), **mejor va a responder** el agente.
* No des nada por sentado: todo lo que no esté explícito, el agente lo va a inventar o deducir… a veces bien, y a veces no.
* La clave es usarlo como parte del flujo, no para reemplazar el juicio técnico, sino para potenciarlo con velocidad y repetibilidad.

---


## 2 – Flujo metodológico recomendado

### 1. **Definir el objetivo funcional**

* Formular qué se quiere lograr con claridad: nueva feature, fix, refactor.
* Es ideal que esto ya venga de un ticket o planning claro.

### 2. **Brainstorming con LLM**

* Usar un modelo tipo Gemini / ChatGPT para refinar la solución técnica antes de abrir Cursor.
* Se busca definir: arquitectura, entidades afectadas, dudas potenciales.

### 3. **Dividir en subtareas claras**

* Fragmentar la solución en etapas pequeñas, cada una con una meta concreta.
* Ej: crear DTO, actualizar controller, agregar test.

### 4. **Pasar al agente** (Cursor)

* Recordá que, por defecto, Cursor toma como contexto **todo el codebase**.
* En bases de código grandes, esto puede generar **pérdida de precisión**: el modelo ve demasiado y no sabe priorizar.
* Para mejorar los resultados:
  * **Restringí el contexto** manualmente:
    * Referenciá explícitamente los archivos que se deben editar.
    * Si querés imitar algo existente, indicá claramente cuál archivo a usar como ejemplo.
    * Cursor permite **etiquetar archivos** para facilitar esta selección (`@files`).
  * **Copiá y pegá fragmentos de documentación relevante** (de librerías, APIs, etc.) si no están indexadas.
  * Algunas librerías populares como React ya están indexadas por defecto y se pueden usar con `@docs`, pero podés **indexar cualquier otra documentación personalizada**.

* ⚠️ **Importante**: los modelos de lenguaje no tienen información actualizada en tiempo real.
  * Tienen una **fecha de corte** hasta la cual fueron entrenados, y todo lo que haya cambiado después de esa fecha **no está contemplado**.
  * Para solucionar esto, Cursor permite crear una **base de conocimiento actualizada** indexando documentación externa.
    * Solo tenés escribir `@docs` luego `Add New Doc` y compartir el link de la documentación seguido del nombre que le quieras asignar.
    * Cursor va a **indexar automáticamente todas las páginas** y las va a tener en cuenta como fuente confiable para implementar sobre esa librería o API.
    * Luego, cuando trabajes sobre esa tecnología, podés decirle:  
      `"Quiero que uses @docs/miLibreríaNueva para implementar este método"`  
      y Cursor va a tener en cuenta esa documentación específica.

* 🧠 También podés copiar y pegar directamente fragmentos de documentación si necesitás algo puntual y no querés indexar todo.

* 🗣️ Para evitar tener que escribir largos prompts cada vez:
  * Podés usar esta app de escritorio que graba tu voz, transcribe lo que decís y lo copia automáticamente al portapapeles:
    👉 [desktop-speech-to-text](https://github.com/romanpcloudx/desktop-speech-to-text)

### 5. **Validar y testear**

* Verificá que el cambio tenga sentido.
* Si está bien, hacé un commit con mensaje claro.
* Si no está bien, corregí manualmente o reintentá con más contexto.

### 6. **Iterar con la siguiente subtarea**

* Repetir el ciclo: indicar, validar, commit.

---


## 3 – Modos de operación en Cursor 🧭

Cursor ofrece tres modos principales según el nivel de autonomía que necesites:


### 🤖 Modo Agente (Agent)

* **Autónomo**: explora, planifica y edita el código por su cuenta.
* Usa herramientas como búsqueda web, terminal, edición multiarchivo.
* Ideal para tareas complejas o repetitivas.
* Cuanto más claro sea tu pedido, mejores serán los resultados.

### 🧰 Modo Manual

* **Preciso y controlado**: actúa solo sobre los archivos que indicás.
* No explora ni toma decisiones propias.
* Ideal cuando sabés exactamente qué querés hacer y dónde.

### 🔎 Modo Ask

* **Solo lectura**: responde preguntas, explica código, busca funciones.
* No modifica nada.
* Ideal para investigar, entender o planificar antes de editar.

> ✅ Sugerencia: empezá con Manual si no confiás aún en el agente o el dominio. Usá Agente para avanzar más rápido cuando tengas objetivos claros. Ask es útil para explorar sin riesgo.

---


## 4 – Uso de Cursor Rules 📜

> "Mientras más contexto tenga, mejor trabaja."

* Los Cursor Rules permiten definir reglas, convenciones y restricciones del proyecto para que el agente trabaje con mayor alineación.
* Estas reglas se escriben en archivos `.mdc` dentro del directorio `.cursor/rules/` del proyecto.
* Podés commitearlas y subirlas al repositorio para que sean compartidas por todos los integrantes del proyecto.

### 🗖️ Mejores prácticas

* Utilizá reglas para evitar acciones no deseadas como:

  * Agregar campos nuevos a entidades sin autorización.
  * Usar librerías o patrones no aprobados.
  * Crear archivos fuera de las ubicaciones convencionales.

* Definí explícitamente:

  * Estilos de código esperados.
  * Ubicaciones y convenciones de carpetas.
  * Formatos de test.
  * Dependencias preferidas.

* Podés crear reglas desde la UI con `Cmd + Shift + P → New Cursor Rule`, o desde el chat con `@/Cursor Rules` → `Add new rule`.

* Las reglas pueden ser:

  * `Always`, siempre aplicadas.
  * `Auto Attached`, aplicadas si se usan ciertos archivos o paths.
  * `Manual`, que se invocan con `@ruleName`.
  * `Agent Requested`, el agente decide si las aplica.

> Estas reglas también son útiles para onboarding: ayudan a que nuevos desarrolladores entiendan cómo se trabaja en el equipo.

🔗 Documentación oficial: [https://docs.cursor.com/context/rules](https://docs.cursor.com/context/rules)

🔍 Ejemplos de reglas curadas para inspirarte o reutilizar: [https://cursor.directory/rules](https://cursor.directory/rules)

---


## 5 – Uso de @Web para búsquedas online 🌐

> Cursor puede buscar en internet por vos, para encontrar información actualizada o documentación relevante.

* La función `@Web` permite realizar búsquedas en la web directamente desde el chat.
* Cursor construye una query basada en lo que estás pidiendo y en el contexto del proyecto, y luego busca en línea para traer contenido útil.
* Esto es útil para:

  * Obtener información actualizada sobre una librería o API.
  * Consultar cambios recientes que no estén en la fecha de corte del modelo de lenguaje.
  * Buscar ejemplos de código, soluciones o mejores prácticas de múltiples fuentes al mismo tiempo.

### 🧠 ¿Cuándo usarlo?

* Cuando notás que el modelo está desactualizado.
* Cuando querés evitar abrir el navegador y buscar manualmente.
* Cuando estás explorando una herramienta nueva o poco documentada internamente.

### 🤖 En modo Agente:

* Cursor puede activar `@Web` automáticamente si detecta que necesita contexto adicional o reciente.
* Esto agiliza los flujos complejos sin intervención manual.

> Tip: También podés escribir `@Web <término>` directamente en el prompt para forzar una búsqueda.

🔗 Más info en: [https://docs.cursor.com/context/web](https://docs.cursor.com/context/@-symbols/@-web)


---


## 6 – Uso de imágenes como contexto 🖼️

> Cursor permite incluir imágenes en la conversación para enriquecer el contexto cuando trabajás con modelos multimodales.

* Podés arrastrar y soltar una imagen directamente en el chat o utilizar la opción de adjuntar.
* Esto es útil para:

  * Compartir un diagrama de arquitectura, flujo o layout visual.
  * Explicar un error a partir de una captura de pantalla.
  * Dar ejemplos visuales de UI/UX, código impreso o resultados esperados.
* El modelo va a interpretar la imagen junto al resto del contexto textual para responder mejor.

---


## 7 – Rol del desarrollador frente al agente

* Ser guía: el agente necesita instrucciones.
* Validar cada paso antes de avanzar.
* Traducir el criterio humano (prioridades, convenciones, estilo) en prompts claros.
* Nunca delegar QA o decisiones de arquitectura críticas al agente sin revisión.

---


## 8 – Buenas prácticas de iteración

* Usar commits pequeños y testeables.
* Agregar comentarios si se rechaza una sugerencia del agente.
* En tareas complejas: documentar el plan antes de pasar a implementación.
* Volver atrás rápido si el agente rompe algo (`git checkout` al hash estable).

---

🚀 **Meta**: convertir el uso de agentes en un *proceso reproducible, claro y controlado*, alineado con la cultura de desarrollo del equipo.
