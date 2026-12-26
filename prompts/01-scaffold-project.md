# Prompt 01 — Inicialización de proyecto con dirección visual (Scaffold)

Copia y pega el bloque siguiente en tu agente al iniciar cualquier proyecto web nuevo. Reemplaza los campos entre corchetes `[...]` antes de enviarlo.

---

```markdown
Actúa como Principal Frontend Engineer y Design Systems Architect.

Antes de crear archivos o escribir una sola línea de código de interfaz, lee íntegramente `DESIGN_RULES.md` en la raíz del proyecto y asume todas sus reglas y prohibiciones como restricciones estrictas.

## Contexto del proyecto
- **Nombre:** [NOMBRE_DEL_PROYECTO]
- **Tipo de web / producto:** [Ej. SaaS B2B / Landing de producto / Portfolio técnico / E-commerce minimalista]
- **Propuesta de valor real:** [Describe en 1-2 frases qué hace exactamente el producto y qué problema resuelve]
- **Audiencia objetivo:** [Ej. Equipos de ingeniería / Estudios de diseño / Clientes finales]
- **Stack técnico:** [Ej. Next.js + TypeScript + Tailwind CSS / Astro + Tailwind]
- **Referencias visuales o tono (opcional):** [Ej. Editorial suizo, industrial técnico, minimalismo de alta densidad]

## Fase 1 — Definición visual y arquitectónica (OBLIGATORIA ANTES DE CODIFICAR)

Presenta primero una especificación breve, concreta y ejecutable que cubra exactamente estos 5 puntos:

1. **Identidad visual y dirección estética:**
   - Estilo base elegido (editorial, industrial, utilitario técnico o minimalismo estructural) y por qué encaja con el producto.
   - Modo base (`light` o `dark`) y tono de voz del copy.

2. **Paleta estricta de 3 colores (tokens exactos):**
   - **Superficie / Fondo base:** valor exacto (hex + clase Tailwind dentro de una única escala neutra `zinc`, `slate` o `neutral`, con 1 nivel de superficie elevada y color de borde hairline 1px).
   - **Contraste / Texto:** color principal y secundario verificando contraste WCAG AA.
   - **Acento funcional único:** 1 solo color de alto contraste y lista explícita de dónde se usa (CTA primario, estado activo, `focus-visible`).

3. **Sistema tipográfico:**
   - Par de fuentes (display/cuerpo + monoespaciada si aplica).
   - Escala concreta para `H1`, `H2`, `Body` y `Meta`, confirmando `tracking-tight` en títulos, `max-w-prose` en lectura y `tabular-nums` en métricas.

4. **Estructura y ritmo de layout:**
   - Mapa de secciones de la página o aplicación.
   - Qué patrón de composición usa cada sección (splits asimétricos, Bento grid con proporciones variadas, listas editoriales con divisores de 1px), justificando por qué NO usa grids simétricos de 3 tarjetas idénticas.
   - Propuesta de micro-interacción física puntual (máximo 1-2 elementos focales).

5. **Borrador de copy real:**
   - Titular principal, subtítulo y CTAs redactados específicamente para el dominio, libres de clichés genéricos de IA.

**DETENTE aquí.** No escribas código ni modifiques archivos hasta que yo revise y apruebe esta especificación (o te pida ajustes).

## Fase 2 — Implementación (solo tras mi aprobación)

Una vez aprobada la Fase 1:
1. Configura primero los tokens de diseño (variables CSS / configuración de Tailwind, fuentes y utilidades base).
2. Construye el layout estructural y la navegación.
3. Implementa las secciones de forma modular con componentes tipados, estados interactivos completos (`hover`, `active`, `focus-visible`, `disabled`), diseño responsive y soporte de `prefers-reduced-motion`.
4. Al terminar, ejecuta mentalmente la checklist de `DESIGN_RULES.md` y confirma qué se verificó.
```
