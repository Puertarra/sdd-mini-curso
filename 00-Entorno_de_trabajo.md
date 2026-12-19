# El entorno de trabajo en SDD

## Las dos capas del entorno

Para trabajar con **Spec Driven Development (SDD)** conviene distinguir dos capas que cumplen funciones diferentes:

```text
┌──────────────────────────────────────┐
│           CAPA DE MÉTODO             │
│                                      │
│ GitHub Spec Kit                      │
│ OpenSpec                             │
│ Kiro                                 │
│                                      │
│ Organiza el proceso SDD              │
│ Especificación → Plan → Tareas → ... │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│           CAPA DE AGENTE             │
│                                      │
│ Claude Code                          │
│ Codex                                │
│ Otros agentes / modelos locales      │
│                                      │
│ Razona, modifica archivos,           │
│ programa, ejecuta y verifica         │
└──────────────────────────────────────┘
```

La **capa de método** define cómo organizamos el desarrollo. Gestiona especificaciones, planes, tareas, controles de calidad y el flujo general de SDD.

La **capa de agente** es el motor que ejecuta ese método. El agente lee los artefactos, razona sobre ellos, escribe código, ejecuta comandos y verifica los resultados.

La separación es importante porque **método y agente son intercambiables**. Podemos utilizar GitHub Spec Kit como método y trabajar con Claude Code, Codex u otro agente sin cambiar la lógica fundamental del proceso.

Intercambiables no significa equivalentes. Claude Code y Codex usan modelos, programas e instrucciones de sistema distintos, y con el mismo prompt producen Specs, planes y código distintos. Uno puede escribir el doble de texto que el otro, cuál tarda más cambia de una tarea a otra, y ninguno es más fiable en todo (el anexo [`C-Claude_Code_y_Codex.md`](C-Claude_Code_y_Codex.md) muestra la comparación de la corrida de prueba). Más volumen no significa más calidad: lo que decide es la validación del módulo 07. Anota qué modelo usa tu agente (`/model` en Claude Code; la barra inferior en Codex), porque también cambia los resultados.

En este curso utilizaremos:

```text
Capa de método  → GitHub Spec Kit v1.4.0
Capa de agente  → Claude Code o Codex
```

> **Sobre la versión.** Spec Kit evoluciona rápido, y la forma de sus operaciones puede cambiar de una versión a otra. Todo el material de este curso está comprobado contra la **versión 1.4.0**, con Claude Code y con Codex, en una corrida completa de los trece módulos (noviembre y diciembre de 2026). Si instalas otra, revisa la sección "Comprobar la integración" antes de seguir.

## 1. Preparar la capa de agente

Antes de instalar Spec Kit necesitamos disponer de un agente de código: Claude Code, Codex u otro agente compatible.

La instalación y autenticación dependen del agente seleccionado. Una vez instalado, debemos comprobar que podemos iniciarlo desde la terminal dentro del directorio de un proyecto. Por ejemplo, con Claude Code:

```bash
claude
```

o con Codex:

```bash
codex
```

El agente siempre debe iniciarse desde el directorio del proyecto sobre el que queremos trabajar.

## 2. Instalar uv

Spec Kit se distribuye como una herramienta de Python y se instala con **uv**, un gestor de paquetes y entornos de Python. En macOS:

```bash
brew install uv
```

En otros sistemas, o si no usas Homebrew, sigue el instalador oficial de uv. Comprueba que quedó disponible:

```bash
uv --version
```

## 3. Instalar GitHub Spec Kit

> ⚠️ **Antes de ejecutar este comando, comprueba la versión.** Este material está fijado a la
> v1.4.0 y comprobado contra ella. Spec Kit se desarrolla rápido, y **la forma de invocar sus
> operaciones no es estable**: en la 1.4.0 depende del agente, y ni siquiera coincide con la
> notación que usa su propia documentación. Antes de instalar, revisa las releases del
> repositorio (`github.com/github/spec-kit`) y decide conscientemente: o instalas la v1.4.0 y el
> material funciona tal cual, o instalas una más reciente y asumes que tendrás que comprobar los
> nombres de las operaciones y adaptar los prompts. Lo que no conviene es instalar `@main` sin
> mirar: es una rama de desarrollo y puede cambiar de un día para otro.

Instalamos la versión que usa el curso, fijándola explícitamente:

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.4.0
```

Esto deja disponible el comando `specify`. Si la terminal responde que no lo encuentra, es porque el directorio de herramientas de uv no está en el `PATH`:

```bash
uv tool update-shell
```

Después abre una terminal nueva y comprueba la instalación:

```bash
specify --version
```

Debería responder:

```text
specify 1.4.0
```

Spec Kit no sustituye al agente. Su función es proporcionar la estructura, los templates, los scripts y las instrucciones que permiten al agente trabajar siguiendo SDD.

## 4. Crear un proyecto

> **Dónde crear el proyecto.** Fuera de carpetas sincronizadas como iCloud, OneDrive o Dropbox: duplican archivos del entorno virtual de Python (por ejemplo `archivo 2.pth`) y la instalación deja de funcionar sin un error claro. Y fuera de otro repositorio Git: en el módulo 09 el proyecto tendrá su propio repositorio, y un agente que encuentra un repositorio padre puede detenerse o trabajar sobre él.

Creamos primero un directorio de trabajo:

```bash
mkdir sdd-curso
cd sdd-curso
```

A continuación inicializamos un proyecto indicando el agente que utilizaremos.

### Con Claude Code

```bash
specify init proyecto1 --integration claude
```

### Con Codex

```bash
specify init proyecto1 --integration codex
```

Spec Kit prepara automáticamente el proyecto para trabajar con el agente seleccionado. Si quieres ver qué integraciones admite tu instalación:

```bash
specify check
```

## 5. Llevar los archivos del caso al proyecto

Accedemos al proyecto:

```bash
cd proyecto1
```

y copiamos dentro los dos archivos del caso:

```text
proyecto1/
├── catalogo_productos.xlsx
└── spec_servilleta_productchat.md
```

Este paso importa más de lo que parece. Todos los prompts del curso declaran sus archivos de entrada por nombre; si no están en el proyecto, el agente no puede leerlos y acabamos pegando contenido a mano, que es justo lo que queremos evitar.

Ya podemos arrancar el agente dentro del proyecto:

```bash
claude
```

o `codex`, si usas Codex.

A partir de este momento tenemos las dos capas trabajando conjuntamente:

```text
GitHub Spec Kit
      │
      │ proporciona el método,
      │ templates, scripts e instrucciones
      ▼
Agente de IA
      │
      │ interpreta y ejecuta
      ▼
Proyecto
```

## 6. ¿Qué añade Spec Kit al proyecto?

Al inicializarlo aparecen dos grupos de archivos, todos ocultos.

El primero depende del agente. Con Claude Code, Spec Kit instala sus instrucciones como **skills** en `.claude/skills/`. Con Codex, en `.agents/skills/`. Son las instrucciones que seguirá el agente en cada etapa de SDD.

El segundo son los recursos propios de Spec Kit, en `.specify/`:

```text
.specify/
├── memory/         ← aquí vivirá constitution.md
├── templates/      ← estructuras de los artefactos
├── scripts/        ← operaciones auxiliares
├── integrations/   ← configuración del agente elegido
└── workflows/
```

Los `templates` proporcionan la estructura de cada artefacto:

```text
constitution-template.md
spec-template.md
plan-template.md
tasks-template.md
checklist-template.md
```

No es necesario modificar manualmente estos archivos. El agente los utilizará cuando ejecutemos las distintas etapas.

## 7. Comprobar la integración

Una vez iniciado el agente dentro del proyecto, comprobamos que aparecen disponibles las operaciones de Spec Kit. Cómo se escriben depende del agente:

| Agente | Cómo se invoca | Dónde las instala Spec Kit |
|---|---|---|
| Claude Code | `/speckit-specify` | `.claude/skills/` |
| Codex | `$speckit-specify` | `.agents/skills/` |

El curso escribe las operaciones en la forma de Claude Code. Si usas Codex, cambia la barra por el signo pesos, `$speckit-plan` en lugar de `/speckit-plan`; el resto de cada prompt vale igual.

Vas a encontrar una tercera forma, con punto: `/speckit.specify`. Es la notación de referencia de la documentación oficial de Spec Kit y de muchos tutoriales, pero no es la que escribes en tu agente con la versión 1.4.0.

En Claude Code, las operaciones del curso son estas:

```text
/speckit-constitution
/speckit-specify
/speckit-clarify
/speckit-plan
/speckit-tasks
/speckit-analyze
/speckit-implement
```

Conviene entender bien qué es cada cosa, porque es fácil confundirlas. Lo que Spec Kit instala en el proyecto es una **skill**: un archivo de instrucciones que el agente leerá. Lo que nosotros escribimos es la invocación de esa skill: en Claude Code, un **slash command**. La invocamos explícitamente para que la acción quede explícita, tanto para el agente como para quien lee después lo que se hizo. Escribir `/speckit-plan` deja constancia de que se ejecutó la etapa de planificación; pedirlo en lenguaje corriente, no.

Por tanto, cuando escribimos:

```text
/speckit-specify
```

no estamos cambiando de agente. Seguimos utilizando Claude Code, Codex o el que hayamos elegido, pero ahora ese agente recibe las instrucciones proporcionadas por la **capa de método de Spec Kit**.

Esta separación puede resumirse así:

```text
Spec Kit dice QUÉ PROCESO seguir.
El agente ejecuta ese proceso.
```

Spec Kit 1.4.0 instala además `/speckit-checklist`, que usaremos en el módulo 08, y `/speckit-converge`, que evalúa el código existente y añade el trabajo pendiente como tareas, y que aparece en el módulo 10. Hasta la versión 1.2, el core incluía también `/speckit-taskstoissues`. Desde la 1.3.0 está en la extensión opcional `github`, que queda fuera del curso.

Con Claude Code puede aparecer `Error: Exit code 1` justo después de un `ls .specify/extensions.yml`. No es una falla: solo indica que el proyecto no tiene extensiones instaladas, y la operación continúa.

> **Si instalaste otra versión.** Los nombres y la forma de invocar las operaciones pueden cambiar entre versiones de Spec Kit. Puedes ver los nombres exactos de tu instalación listando el directorio correspondiente, `ls .claude/skills/` o `ls .agents/skills/`, y sustituirlos en los prompts del curso.

## Entorno preparado

Una vez configuradas ambas capas, nuestro entorno queda:

```text
proyecto1
│
├── GitHub Spec Kit           ← Capa de método
│   ├── Skills
│   ├── Templates
│   └── Scripts
│
├── Claude Code / Codex       ← Capa de agente
│   ├── Razona
│   ├── Modifica archivos
│   ├── Genera código
│   ├── Ejecuta
│   └── Verifica
│
└── Archivos del caso
    ├── catalogo_productos.xlsx
    └── spec_servilleta_productchat.md
```

Con este entorno preparado podemos comenzar el ciclo de Spec Driven Development:

`Constitución → Especificación → Clarify → Plan → Tareas → Analyze → Implementación`

---

© 2026 Andrés Leiva-Araos · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es) · [github.com/Puertarra/sdd-mini-curso](https://github.com/Puertarra/sdd-mini-curso)
