# La Implementación en SDD

## ¿Qué es la Implementación?

La **Implementación (Implement)** es el paso en el que los artefactos desarrollados durante Spec Driven Development se transforman finalmente en código ejecutable. No es una quinta etapa: las cuatro etapas producen artefactos y ya terminaron; esto es la ejecución de lo que esos artefactos definen.

A diferencia del desarrollo tradicional, no comenzamos a programar directamente desde una idea o un prompt. Antes de llegar aquí hemos construido progresivamente el contexto necesario:

```text
Constitución
     ↓
Especificación
     ↓
Clarify
     ↓
Plan
     ↓
Tareas
     ↓
Analyze
     ↓
Implementación
```

En esta etapa, la implementación puede delegarse en gran medida al **agente de IA**, porque las principales decisiones ya fueron tomadas y documentadas.

## Implementación con GitHub Spec Kit

En **GitHub Spec Kit**, iniciamos este paso con `/speckit-implement`. Plantilla del prompt (completa lo que está entre corchetes):

```text
/speckit-implement

ROL
Actúa como desarrollador. Implementa lo que está especificado, ni más ni menos.

CONTEXTO
[Tu producto], con los artefactos ya revisados por Analyze y corregidos.

ENTRADA
tasks.md como guía principal, más spec.md, plan.md, data-model.md y
.specify/memory/constitution.md. [Los datos de origen, si existen.]

SALIDA ESPERADA
El código de la aplicación, con las tareas de tasks.md marcadas a medida que se
completan. Para cada tarea: implementar, ejecutar su verificación y corregir
hasta que pase.

RESTRICCIONES
[No modifiques los datos de origen bajo ninguna circunstancia.] No implementes
nada que no tenga una tarea en tasks.md; si detectas que falta algo, detente y
dímelo en lugar de añadirlo. Si una tarea resulta ambigua, pregunta antes de
decidir.

CRITERIO DE ACEPTACIÓN
La aplicación arranca. Cada criterio de aceptación de spec.md puede comprobarse
manualmente. [Los datos de origen siguen intactos.]
```

> [!NOTE]
> **En nuestro caso de ejemplo**
>
> El prompt completo:
>
> ```text
> /speckit-implement
>
> ROL
> Actúa como desarrollador. Implementa lo que está especificado, ni más ni menos.
>
> CONTEXTO
> ProductChat, con los artefactos ya revisados por Analyze y corregidos.
>
> ENTRADA
> tasks.md como guía principal, más spec.md, plan.md, data-model.md y
> .specify/memory/constitution.md. El archivo de datos es catalogo_productos.xlsx.
>
> SALIDA ESPERADA
> El código de la aplicación, con las tareas de tasks.md marcadas a medida que se
> completan. Para cada tarea: implementar, ejecutar su verificación y corregir
> hasta que pase.
>
> RESTRICCIONES
> No modifiques catalogo_productos.xlsx bajo ninguna circunstancia. No implementes
> nada que no tenga una tarea en tasks.md; si detectas que falta algo, detente y
> dímelo en lugar de añadirlo. Si una tarea resulta ambigua, pregunta antes de
> decidir.
>
> CRITERIO DE ACEPTACIÓN
> La aplicación arranca. Cada criterio de aceptación de spec.md puede comprobarse
> manualmente. El archivo catalogo_productos.xlsx tiene la misma fecha de
> modificación que antes de empezar.
> ```
>
> > Este prompt está en `prompts/07.1-implement.txt`, listo para copiar. Si lo modificas, hazlo allí: ese archivo es la versión de referencia.

El agente utiliza los artefactos generados previamente, especialmente:

```text
spec.md
plan.md
tasks.md
data-model.md
contracts/
research.md
quickstart.md
```

No todos los proyectos tendrán necesariamente todos estos archivos.

El elemento central es `tasks.md`. El agente recorre las tareas definidas, respeta sus dependencias y comienza progresivamente la construcción de la aplicación.

## Ejecución de las tareas

Las tareas que se implementan son las de `tasks.md` ya corregidas por Analyze: se implementa la versión corregida, no la primera que salió.

> [!NOTE]
> **En nuestro caso de ejemplo**
>
> Tenemos tareas provenientes del refinamiento de nuestras historias de usuario:
>
> ```text
> [HU1.1] Buscar productos por nombre.
> [HU1.2] Buscar productos por categoría.
> [HU1.3] Buscar productos por características.
> [HU1.4] Obtener múltiples resultados.
>
> [HU2.1] Consultar los atributos disponibles de un producto.
> [HU2.3] Informar cuando un atributo solicitado no está disponible.
>
> [HU3.1] Detectar consultas sobre productos inexistentes.
> [HU3.2] Informar al usuario cuando no se encuentran productos.
> [HU3.3] Evitar respuestas con información que no existe en la fuente.
>
> [HU4.1] Aplicar las equivalencias de categoría definidas en RN2.
> [HU4.2] Convertir las unidades de memoria según RN3.
> [HU4.3] Descartar los atributos condicionales según RN4.
> [HU4.4] Informar los SKU duplicados con valores en conflicto según RN5.
> [HU4.5] Indicar el SKU de origen en cada respuesta.
> ```
>
> Esta lista ya no es la que generó `/speckit-tasks`: incorpora las correcciones que Analyze recomendó en el módulo anterior. `HU2.2` desapareció, consolidada con `HU2.1`, y las validaciones que faltaban para `HU3.2` y `HU4.4` se añadieron a la fase correspondiente. Ese es el efecto de la puerta de calidad: se implementa la versión corregida, no la primera que salió.

Durante la implementación, el agente va completando estas unidades de trabajo y marcándolas en `tasks.md`.

La trazabilidad que construimos durante las etapas anteriores llega entonces hasta el código:

```text
Requisito
   ↓
Historia de Usuario
   ↓
Historia refinada
   ↓
Plan
   ↓
Task
   ↓
Código
   ↓
Verificación
```

## El bucle agéntico

Una característica importante de esta etapa es que el agente no debería limitarse a generar código una sola vez. Para cada tarea puede ejecutar un pequeño **bucle agéntico**:

```text
  Analizar la tarea
         ↓
     Planificar
         ↓
    Implementar
         ↓
   ┌→  Verificar
   │       ↓
   │   ¿Cumple?
   │    ↙      ↘
   │   No        Sí  →  Tarea completada
   │    ↓
   └─ Corregir
```

Por ejemplo, para:

```text
[HU1.2] Implementar búsqueda de productos por categoría.
```

el agente puede identificar los componentes afectados, implementar la funcionalidad, ejecutar las pruebas correspondientes y comprobar que el comportamiento satisface los requisitos definidos. Si la verificación falla, vuelve sobre la implementación hasta resolver el problema.

> [!NOTE]
> **En nuestro caso de ejemplo**
>
> Esa verificación es concreta y tiene una respuesta correcta conocida: la búsqueda por categoría debe devolver también los equipos cargados como `Portatiles` y `Portátiles`, no solo los cargados como `Notebooks`.

Por eso la calidad de las etapas anteriores resulta fundamental. Cuanto más claros sean la Especificación, el Plan y las Tasks, menos decisiones tendrá que improvisar el agente durante estos ciclos.

## Ejecución en paralelo

Cuando `tasks.md` identifica tareas independientes, algunas pueden ejecutarse en paralelo.

Por ejemplo:

```text
[P] [HU1.1] Implementar búsqueda por nombre.
[P] [HU1.2] Implementar búsqueda por categoría.
[P] [HU1.3] Implementar búsqueda por características.
```

La marca `[P]` indica que esas tareas *pueden* ejecutarse en paralelo, no que vayan a hacerlo. Spec Kit no ejecuta nada por sí mismo: `/speckit-implement` le entrega al agente el flujo de implementación, y es el agente quien decide si delega trabajo en subagentes. Claude Code y Codex admiten subagentes, pero en ambos casos la delegación hay que pedirla explícitamente, agregando al prompt de implementación una instrucción como esta:

```text
Antes de la fase 3, revisa las tareas marcadas [P]: comprueba que no
dependan entre sí ni modifiquen los mismos archivos, y delega en
subagentes solo los grupos realmente independientes. Espera a que todos
terminen, ejecuta las pruebas y comprueba los criterios de aceptación
antes de pasar a la fase 4.
```

El agente principal sigue siendo responsable del resultado: coordina el trabajo, espera a los subagentes y verifica la integración antes de continuar. Por eso conviene delegar grupos de tareas independientes, y no crear un subagente por cada `[P]` de forma automática. La independencia se mide por archivos: la regla de Spec Kit es que las tareas que modifican los mismos archivos se ejecutan en secuencia. Las tres búsquedas del ejemplo probablemente terminen en el mismo módulo del código, y en ese caso irán una tras otra aunque estén marcadas con `[P]`.

Si necesitas control completo sobre cuántos agentes trabajan y en qué, la alternativa es abrir una sesión por grupo de tareas, cada una en su propia copia del repositorio, e integrarlas después. Ese esquema se desarrolla en el módulo 11.

Esto permite que `tasks.md` no sea simplemente una lista de trabajo, sino también una estructura que ayuda a coordinar la ejecución agéntica.

## Verificación automática y manual

Que todas las tareas aparezcan como completadas no significa que el desarrollo haya terminado. Una vez finalizada la implementación automática debemos **ejecutar la aplicación y validarla**.

Conviene preparar una lista de preguntas con respuesta conocida, al menos una por criterio de aceptación, y comprobar cada una contra los datos reales. Esa es la diferencia entre una validación manual y una impresión general de que la aplicación funciona.

> [!NOTE]
> **En nuestro caso de ejemplo**
>
> La lista de comprobación manual, entre otras preguntas:
>
> ```text
> ¿Puedo consultar un producto por nombre?
>
> Al preguntar por notebooks, ¿aparecen también los cargados como Portatiles?
>
> Al preguntar por notebooks con 32 GB, ¿salen los cuatro correctos?
>
> ¿Queda fuera el NB-1003, que solo es ampliable a 32 GB?
>
> Al preguntar el precio del ThinkBook 14, ¿me advierte del conflicto en NB-1001?
>
> Al preguntar el precio del Monitor LG UltraWide, ¿dice que no está disponible?
>
> Al preguntar el stock del NB-1007, cuyo valor es Si, ¿responde disponible?
>
> ¿Cada respuesta indica el SKU del que salió el dato?
>
> ¿Qué ocurre cuando el producto no existe?
>
> ¿El chatbot evita inventar productos o características?
> ```
>
> Cada una de estas preguntas tiene una respuesta correcta que podemos comprobar abriendo `catalogo_productos.xlsx`. Esa es la diferencia entre una validación manual y una impresión general de que la aplicación funciona.

Esta validación permite detectar problemas que las verificaciones automáticas pueden no haber identificado, especialmente relacionados con interacción, presentación y experiencia de usuario.

> **Las pruebas en verde no prueban que la aplicación funcione.** Todas las pruebas pueden pasar con una aplicación que no responde ninguna consulta, por ejemplo porque el modelo de lenguaje está simulado en todas ellas, o con una interfaz que ignora una funcionalidad recién implementada. Las pruebas comprueban lo que el agente decidió probar, y el mismo agente escribió el código. Cuando una prueba falla, el agente también puede ajustar la prueba a su implementación en vez de corregir el código: revisa el diff de las pruebas, no solo su resultado.

Una comprobación que se suele pasar por alto: el código de producción no debe leer nada de `specs/`. Si lo hace, la aplicación deja de arrancar cuando esa carpeta no está, por ejemplo al entregarle el código a otro equipo (módulo 12).

## La implementación no termina el ciclo

Cuando la validación pasa, actualiza a mano el campo `Status` del encabezado de `spec.md`, de `Draft` a `Implementada`. Spec Kit no lo hace, y una Spec que sigue diciendo `Draft` confunde a quien la audite después (módulo 10).

**Implement es la última etapa de esta primera vuelta, pero no necesariamente el final del desarrollo.**

Al ejecutar y utilizar la aplicación pueden aparecer errores, comportamientos mejorables o nuevas necesidades.

Por ejemplo, durante la validación podríamos descubrir que:

```text
La presentación de múltiples productos no es suficientemente clara.

Queremos incorporar una página inicial.

Necesitamos mejorar la interfaz gráfica.

Una determinada consulta no se interpreta correctamente.

Aparece un caso en los datos que ninguna regla cubre.

Queremos añadir una nueva funcionalidad.
```

El quinto caso es el que más fácilmente nos devuelve al Vibe Coding. La tentación es parchear el código; lo correcto es añadir la regla a la Especificación y dejar que el cambio baje por el ciclo, porque es una regla de negocio nueva, no un error de implementación.

> [!NOTE]
> **En nuestro caso de ejemplo**
>
> El quinto caso es el más probable: si la semana que viene alguien carga un producto con la RAM en gigabytes escritos con coma, la tentación es parchear el código de normalización. La regla nueva va primero a la Especificación.

Aquí es importante distinguir entre **corregir una implementación incorrecta** y **cambiar lo que queremos construir**.

Si la aplicación no cumple algo que ya estaba especificado, corregimos la implementación correspondiente.

Si descubrimos una nueva necesidad, debemos incorporarla al ciclo de SDD:

```text
Nueva necesidad
      ↓
Actualizar Especificación
      ↓
Revisar Plan
      ↓
Actualizar Tasks
      ↓
Analyze
      ↓
Implementación
      ↓
Validación
```

De esta forma evitamos volver al Vibe Coding introduciendo cambios directamente mediante prompts sobre el código sin actualizar los artefactos que constituyen la fuente de verdad del proyecto.

## SDD como ciclo

El proceso completo puede entenderse finalmente como:

```text
Constitución
     ↓
Especificación
     ↓
Clarify
     ↓
Plan
     ↓
Tareas
     ↓
Analyze
     ↓
Implementación
     ↓
Validación
     ↓
Nuevos requisitos / correcciones
     ↺
```

La primera implementación no tiene por qué ser definitiva. **Spec Driven Development es iterativo**: cada ciclo permite evolucionar el producto manteniendo alineados los requisitos, las decisiones técnicas, las tareas y el código.

La diferencia fundamental es que la iteración no consiste simplemente en pedirle a la IA que modifique el código. Cuando cambia el producto, **actualizamos primero su especificación y propagamos el cambio de manera controlada hasta la implementación**.

---

© 2026 Andrés Leiva-Araos · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) · [github.com/Puertarra/sdd-mini-curso](https://github.com/Puertarra/sdd-mini-curso)
