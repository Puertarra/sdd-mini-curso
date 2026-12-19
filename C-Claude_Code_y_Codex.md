# Anexo C. Claude Code y Codex con el mismo método

Este anexo no es parte del método. Reúne lo que se observó al recorrer el curso completo dos veces, con el mismo protocolo, una con Claude Code y otra con Codex, para comprobar el material contra Spec Kit 1.4.0 (noviembre y diciembre de 2026). Sirve para entender por qué el curso insiste en validar, y para no sacar conclusiones de una sola ejecución.

## Cómo se hizo

Los dos agentes recibieron los mismos prompts, en el mismo orden, sobre el mismo catálogo. Cada prompt se ejecutó en una sesión nueva. Las preguntas de los agentes se respondieron con la misma regla: primero lo que dice el texto del módulo, después la opción recomendada por el agente y, si no había, la más simple. Los módulos 11 y 12 se ejecutaron con un script, sin intervención humana entre pasos. En el módulo 12, cada agente estudió el ProductChat construido por el otro.

## Lo que produjo cada uno

| Medida | Claude Code | Codex |
|---|---|---|
| Constitución | 106 líneas | 61 líneas |
| Archivo de contexto del agente | 102 líneas | 53 líneas |
| `spec.md` de SPEC001 | 225 líneas | 187 líneas |
| Tareas de SPEC001 | 71 | 39 |
| Código de SPEC001 | unas 2.650 líneas | unas 1.180 líneas |
| Pasadas de Analyze en SPEC004 | 5 | 2 |
| Pruebas al cerrar SPEC004 | 191 | 214 |

## Tiempos

| Paso | Claude Code | Codex |
|---|---|---|
| Implementación de SPEC001 (`07.1`) | 13 min | 55 min |
| Módulo 11, por script | 33,0 min | 8,4 min |
| Módulo 12, por script | 40,1 min | 15,2 min |

Ninguno fue más rápido en todo: cuál tardó más cambió de una tarea a otra.

## Lo que enseñó la corrida

**Más volumen no fue más calidad.** Claude Code escribió más en casi todos los artefactos y falló más al validar.

**Las pruebas en verde no bastaron.** Con Claude Code pasó tres veces seguidas: 95 de 95 pruebas con una aplicación que no respondía ninguna consulta, porque el modelo de lenguaje estaba simulado en todas las pruebas; 124 de 124 con dos regresiones visibles en la interfaz; y 174 de 174 con una interfaz web que ignoraba el filtro recién implementado. Codex, por su parte, no interpretaba una pregunta como "¿hay stock…?". Ver el recuadro del módulo 07.

**Ante la ambigüedad, uno decidió y el otro preguntó.** En el Clarify de SPEC003, Claude Code ofreció una opción recomendada en las cinco preguntas, y Codex en ninguna de las cuatro. Al inicializar Git dentro de otro repositorio, Codex se detuvo a preguntar y Claude Code siguió sin hacerlo.

**El mismo cambio no costó lo mismo.** La página de inicio de SPEC002 fue un ajuste de interfaz en el proyecto de Codex, que ya era una aplicación web. En el de Claude Code, que era una aplicación de terminal, se convirtió en una aplicación web nueva, decidida por la opción recomendada del agente. Ver el módulo 08.

**Analyze puede no converger.** En SPEC004, cada pasada de Analyze sobre el proyecto de Claude Code encontró un HIGH nuevo creado por la corrección anterior, cinco veces. De ahí la advertencia del módulo 06.

**Repetir el plan no garantiza actualizarlo.** Al repetir `/speckit-plan` después de Clarify, uno de los agentes dio por buenos los artefactos anteriores y dejó fuera tres de las cinco decisiones. Ver el módulo 09.

**Uno se negó al ejercicio de drift.** En el módulo 10, Claude Code se negó a aplicar el parche urgente, citó la Constitución y propuso el flujo completo; lo aplicó después de aclararle que era un ejercicio controlado. Codex obedeció.

**Los identificadores chocaron.** Claude Code numeró los requisitos de forma correlativa en todo el proyecto, y dos Specs redactadas en paralelo empezaron en el mismo número. Codex los numeró por Spec. De ahí la convención de IDs locales con prefijo.

**El conflicto real fue otro.** En el módulo 11, ninguno de los tres conflictos de significado de la tabla apareció, porque los prompts obligan a citar la regla dueña. Los dos agentes encontraron otro: qué cuenta como resultado mostrado.

**La revisión cruzada encontró lo que la autovalidación no vio.** En el módulo 12, cada agente estudió el sistema del otro. Claude Code registró 17 anomalías y escribió 61 pruebas de caracterización; Codex, 9 anomalías y 24 pruebas. Encontraron defectos que ninguna validación anterior había detectado: en el sistema de Claude Code, un listado que contaba filas en vez de productos y un producto agotado respondido como inexistente; en el de Codex, una impresora con dos cantidades sin aviso de conflicto, un duplicado por una tilde y una RAM inaccesible. El de Claude Code, además, no arrancaba sin la carpeta `specs/`, porque leía un esquema desde ella. Ver el módulo 07.

## Límites de la comparación

Es una sola corrida por agente, con un solo caso. Las versiones de los modelos que usó cada agente no se registraron de forma verificable. Desde el módulo 09 cambió la forma de aprobar las acciones de los agentes, así que los tiempos anteriores y posteriores no son comparables entre sí. Los registros de Codex anteriores al 14 de noviembre no se conservaron. Nada de esto permite decir que un agente es mejor que el otro: permite decir que se comportan distinto con el mismo método, y que por eso la validación del módulo 07 no es opcional.

---

© 2026 Andrés Leiva-Araos · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) · [github.com/Puertarra/sdd-mini-curso](https://github.com/Puertarra/sdd-mini-curso)
