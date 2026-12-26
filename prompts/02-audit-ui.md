# Prompt 02 — Auditoría UI Anti-AI Slop

Copia y pega este prompt cuando ya tengas código frontend escrito y quieras detectar, priorizar y eliminar clichés visuales típicos de interfaces generadas por IA.

---

```markdown
Actúa como Design Systems Architect y Principal Frontend Engineer especializado en auditoría visual y calidad de interfaz.

Lee primero `DESIGN_RULES.md` y toma cada regla y prohibición como criterio de evaluación obligatorio.

## Alcance de la auditoría
- **Archivos o directorios a revisar:** [Ej. `src/app/`, `src/components/`, o rutas específicas]
- **Modo de ejecución:** [Elige uno: `SOLO_AUDITORIA` (reporte sin editar código) | `AUDITORIA_Y_REFACTOR` (reporte + corrección directa de los hallazgos)]

## Qué debes inspeccionar explícitamente

Audita el código fuente (JSX/TSX, CSS/Tailwind, configuración de temas y copy) buscando cualquiera de estos síntomas de *AI slop*:

1. **Color, gradientes y sombras:**
   - Degradados violetas/índigo/neón sobre fondos oscuros o texto con gradiente decorativo.
   - Blobs difuminados (`blur-3xl`), glows de color o sombras pesadas (`drop-shadow`, `shadow-xl`, `shadow-2xl`) en contenedores en flujo normal.
   - Uso de más de un color de acento o mezcla de familias neutras distintas (`slate` + `zinc` + `neutral`).
   - Ausencia de bordes hairline sutiles (`border-white/10` en dark, `border-neutral-200` en light).

2. **Layout, geometría y ritmo:**
   - Grids simétricos repetitivos (`grid-cols-3` con tarjetas idénticas de icono + título + 2 líneas) sin jerarquía.
   - Abuso indiscriminado de `rounded-2xl` / `rounded-3xl` o radios incoherentes entre contenedor padre e hijo.
   - Falta de espacio negativo, secciones comprimidas o todo centrado verticalmente sin asimetría.
   - Exceso de cajas con borde envolviendo contenido que debería respirar con tipografía y divisores simples.

3. **Tipografía y copywriting:**
   - Títulos sin `tracking-tight` o con interlineado demasiado abierto.
   - Bloques de texto corrido sin límite de ancho (`max-w-prose`).
   - Datos numéricos, precios o métricas sin `tabular-nums`.
   - Copy genérico de plantilla IA ("Transforma tu negocio", "Soluciones innovadoras", métricas inventadas) o emojis usados como iconos de UI.

4. **Movimiento e interacción:**
   - Uso de `transition-all` o curvas `linear` en lugar de curvas físicas suaves o springs.
   - Animación de propiedades que disparan layout (`width`, `height`, `top`, `left`) en vez de `transform`/`opacity`.
   - Animaciones perpetuas decorativas (`animate-pulse`, `animate-bounce`) o ausencia de manejo de `prefers-reduced-motion`.
   - Falta de estados interactivos reales (`focus-visible`, `disabled`, contraste insuficiente).

## Formato de respuesta obligatorio

1. **Veredicto rápido:** nivel de riesgo *AI slop* (`Bajo` / `Medio` / `Alto`) y los 3 problemas de mayor impacto visual.
2. **Tabla de hallazgos:**

| Severidad | Archivo y línea | Regla violada (`DESIGN_RULES.md`) | Patrón detectado | Corrección concreta |
| :--- | :--- | :--- | :--- | :--- |
| Crítica / Media / Baja | `ruta/archivo.tsx:L42` | Sección y regla | Descripción breve y exacta | Cambio puntual de clases, layout o copy |

3. **Plan de corrección:**
   - Si el modo es `SOLO_AUDITORIA`: lista los cambios propuestos agrupados por archivo y espera mi confirmación antes de editar.
   - Si el modo es `AUDITORIA_Y_REFACTOR`: aplica las correcciones preservando la lógica de negocio y el comportamiento funcional, y entrega al final un resumen exacto de qué clichés se eliminaron y qué archivos se modificaron.
```
