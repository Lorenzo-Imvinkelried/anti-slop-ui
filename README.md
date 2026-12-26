# anti-slop-ui

Sistema de diseño base, manifiesto de restricciones visuales y catálogo de prompts para construir interfaces web con criterio de diseño real, evitando los patrones genéricos típicos de sitios generados por IA (*AI slop*).

## Estructura del repositorio

```text
anti-slop-ui/
├── README.md
├── DESIGN_RULES.md              # Manifiesto de reglas obligatorias y prohibiciones visuales
├── SITES_REFERENCE.md           # Catálogo curado de librerías, generadores y auditores
├── prompts/
│   ├── 01-scaffold-project.md   # Prompt para definir dirección visual y estructura antes de codificar
│   └── 02-audit-ui.md           # Prompt para auditar y refactorizar clichés de IA en código existente
└── components/
    └── README.md                # Índice y convenciones para componentes .tsx reutilizables
```

## Cómo usar este repositorio como base

### 1. Clonar localmente

```bash
git clone https://github.com/Lorenzo-Imvinkelried/anti-slop-ui.git
```

Mantén este repositorio en una ruta fija de tu máquina (por ejemplo `~/repos/anti-slop-ui` o `C:\dev\anti-slop-ui`) para reutilizar sus reglas y prompts en cualquier proyecto nuevo.

### 2. Enlazar `DESIGN_RULES.md` en proyectos nuevos

El objetivo es que el agente de código cargue `DESIGN_RULES.md` automáticamente en cada sesión. Puedes **copiarlo** (proyecto independiente) o **enlazarlo simbólicamente** (siempre sincronizado con tus cambios en `anti-slop-ui`).

#### Cursor (`.cursorrules` o `.cursor/rules/`)

- **Opción rápida (`.cursorrules` en la raíz del proyecto destino):**

```bash
# macOS / Linux (symlink)
ln -s /ruta/a/anti-slop-ui/DESIGN_RULES.md ./.cursorrules

# macOS / Linux (copia independiente)
cp /ruta/a/anti-slop-ui/DESIGN_RULES.md ./.cursorrules
```

```powershell
# Windows PowerShell (copia independiente)
Copy-Item "C:\ruta\a\anti-slop-ui\DESIGN_RULES.md" ".\.cursorrules"

# Windows PowerShell (symlink — requiere Modo Desarrollador o consola elevada)
New-Item -ItemType SymbolicLink -Path ".\.cursorrules" -Target "C:\ruta\a\anti-slop-ui\DESIGN_RULES.md"
```

- **Opción moderna de Cursor (`.cursor/rules/design-rules.mdc`):** crea `.cursor/rules/design-rules.mdc` con frontmatter `alwaysApply: true` y pega o referencia el contenido de `DESIGN_RULES.md`.

#### Claude Code (`CLAUDE.md`)

En la raíz del proyecto destino, crea o edita `CLAUDE.md` y agrega una importación directa o copia el manifiesto:

```markdown
# Instrucciones del proyecto

## Diseño y UI
@./DESIGN_RULES.md
```

O enlaza directamente `DESIGN_RULES.md` como `CLAUDE.md` si el proyecto aún no tiene uno:

```bash
# macOS / Linux
ln -s /ruta/a/anti-slop-ui/DESIGN_RULES.md ./CLAUDE.md
```

```powershell
# Windows PowerShell
Copy-Item "C:\ruta\a\anti-slop-ui\DESIGN_RULES.md" ".\CLAUDE.md"
```

#### Windsurf / Otros agentes

Enlaza o copia `DESIGN_RULES.md` como `.windsurfrules`, `AGENTS.md` o en la carpeta de reglas de tu herramienta, según la convención de tu editor.

## Flujo de trabajo recomendado

1. **Inicializar reglas:** enlaza o copia `DESIGN_RULES.md` en la raíz del proyecto nuevo.
2. **Definir antes de programar:** ejecuta el prompt de [`prompts/01-scaffold-project.md`](./prompts/01-scaffold-project.md) para acordar identidad visual, paleta de 3 roles cromáticos y layout antes de generar el primer componente.
3. **Referenciar bloques probados:** consulta [`SITES_REFERENCE.md`](./SITES_REFERENCE.md) y [`components/README.md`](./components/README.md) en lugar de pedirle al agente que invente patrones complejos desde cero.
4. **Auditar antes de publicar:** corre [`prompts/02-audit-ui.md`](./prompts/02-audit-ui.md) sobre el frontend implementado para detectar y eliminar cualquier regresión hacia patrones genéricos de IA.
