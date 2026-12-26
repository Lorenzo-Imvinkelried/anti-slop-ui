# DESIGN_RULES.md — Manifiesto Anti-AI Slop

Este archivo define restricciones visuales y arquitectónicas **obligatorias** para cualquier interfaz web generada o modificada en este proyecto. Ante cualquier ambigüedad estética, las reglas de este documento prevalecen sobre los valores por defecto del modelo o de la librería de componentes.

---

## 0. Principio rector

Ningún componente o vista se escribe sin una decisión explícita de **jerarquía, superficie, contraste y ritmo**. La estética debe derivar de la función del producto (editorial, industrial, utilitario técnico o minimalismo estructural), nunca de decoración genérica.

---

## 1. Prohibiciones absolutas (Anti-AI Slop)

Todo lo listado a continuación está **estrictamente prohibido** salvo autorización explícita del usuario por requisito de marca:

- **Degradados violetas/índigo sobre fondos oscuros:** prohibido usar fondos, encabezados, textos o tarjetas con gradientes `purple`, `violet`, `indigo`, `fuchsia` o `cyan/pink` sobre `#000`, `bg-slate-950` o `bg-zinc-950` (ej. `bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500`).
- **Brillos neón y blobs ambientales:** prohibido insertar orbes difuminados (`blur-3xl` decorativos), resplandores detrás de tarjetas o botones (`shadow-indigo-500/50`, `drop-shadow-[0_0_...]`) y bordes luminosos tipo "gamer/cyberpunk" sin función real.
- **Grids simétricos de 3 tarjetas idénticas sin jerarquía:** prohibido resolver secciones de características o beneficios con el patrón repetitivo `grid-cols-3` donde las 3 tarjetas tienen exactamente la misma estructura (`[icono en caja] + título + 2 líneas de texto`).
- **Copywriting de relleno genérico:** prohibido usar titulares, subtítulos o placeholders clichés como:
  - *"Transforma tu negocio con IA"*, *"Soluciones innovadoras"*, *"Lleva tu flujo al siguiente nivel"*, *"Potencia tu productividad"*, *"El futuro de..."*, *"Todo en uno"*.
  - Métricas falsas genéricas (*"99.9% de satisfacción"*, *"10x más rápido"*, *"+10,000 usuarios felices"*).
  - Usar siempre copy específico del dominio, concreto y verificable.
- **Abuso de bordes redondeados excesivos:** prohibido aplicar `rounded-2xl` o `rounded-3xl` de forma indiscriminada a tarjetas, inputs, botones y contenedores.
- **Adornos de plantilla IA:** prohibido usar emojis como sustitutos de iconos de interfaz, badges tipo píldora con punto parpadeante (`animate-pulse`) encima de cada H1, o animaciones perpetuas (`animate-bounce`, flotación constante) que distraen de la lectura.

---

## 2. Tipografía y Jerarquía

### Escala y contraste
- Construir una jerarquía clara mediante **contraste real de tamaño, peso y opacidad/tono**, no solo cambiando `14px` por `16px`.
- Separar nítidamente 4 niveles: `Display / H1`, `Section Heading (H2/H3)`, `Body` y `Meta / Label` (etiquetas técnicas en mayúsculas sutiles o monoespaciadas).

### Pares tipográficos recomendados
Elegir **un único sistema** por proyecto (máximo 2 familias, o 3 solo si la tercera es monoespaciada para código/datos):

| Dirección estética | Display / Títulos | Cuerpo | Datos / Código |
| :--- | :--- | :--- | :--- |
| **Técnico / SaaS / DevTools** | `Geist Sans` | `Geist Sans` | `Geist Mono` |
| **Producto moderno / Limpio** | `Plus Jakarta Sans` | `Inter` | `JetBrains Mono` o `Geist Mono` |
| **Editorial / Estudio** | `Newsreader` o `Instrument Serif` | `Inter` o `Geist Sans` | `Geist Mono` |

### Micro-tipografía obligatoria
- **Títulos ajustados:** aplicar tracking negativo (`tracking-tight` o `tracking-[-0.025em]`) e interlineado compacto (`leading-[1.05]` a `leading-[1.15]`) en `H1` y `H2`.
- **Ancho de lectura controlado:** limitar bloques de texto corrido a `max-w-prose` (`60ch–68ch`). Nunca extender párrafos de ancho completo sobre viewports desktop.
- **Balance visual:** usar `text-balance` en titulares y `text-pretty` en párrafos.
- **Números tabulares:** aplicar `tabular-nums` (`font-variant-numeric: tabular-nums`) de forma obligatoria en precios, métricas, tablas, fechas y contadores dinámicos.

---

## 3. Color y Superficies

### Paleta monocromática + 1 acento
- Elegir **una sola escala neutra** por proyecto (`zinc`, `slate` o `neutral`). No mezclar grises fríos (`slate`) con grises cálidos (`stone`) en la misma interfaz.
- Definir **un único color de acento funcional de alto contraste**, reservado exclusivamente para:
  1. Acción primaria (CTA principal).
  2. Estados activos, selección y anillo de foco (`focus-visible`).
  3. Indicadores de énfasis indispensables.
- Los colores semánticos (`success`, `warning`, `danger`) solo se usan para feedback real del sistema, nunca como decoración.

### Profundidad y bordes
- Construir jerarquía de planos mediante **diferencias sutiles de luminosidad** entre fondo, superficie elevada y elementos interactivos.
- Usar **bordes hairline de 1px** con baja opacidad o contraste controlado en lugar de sombras pesadas:
  - Modo oscuro: `border border-white/10` (hover: `border-white/20`).
  - Modo claro: `border border-neutral-200` o `border-zinc-200` (hover: `border-neutral-300`).
- **Prohibido** depender de `drop-shadow`, `shadow-xl` o `shadow-2xl` para separar tarjetas en el flujo normal del documento. Reservar sombras muy contenidas únicamente para capas flotantes reales (popovers, tooltips, menús desplegables, modales).

### Disciplina de radios (`border-radius`)
- Mantener una escala de radios sobria y coherente (ej. `rounded-sm` / `rounded-md` para controles e inputs; `rounded-lg` o `rounded-xl` como techo para contenedores mayores).
- En contenedores anidados, respetar la relación óptica: `radio_interno = radio_externo - padding` (o usar radio estrictamente menor en el hijo).

### Contraste
- Garantizar como mínimo **WCAG AA**: `4.5:1` en texto normal y `3:1` en texto grande, iconos funcionales y bordes de controles de formulario.

---

## 4. Layout y Ritmo

### Asimetría y composición
- Priorizar **layouts asimétricos y con tensión intencional** (splits `7/5`, `8/4`, encabezados alineados a la izquierda con bloques de detalle desplazados, grillas editoriales de 12 columnas) frente a bloques centrados en columna única repetidos en toda la página.
- Cuando se utilicen **Bento grids**, variar obligatoriamente proporciones y densidad (`col-span-2`, `row-span-2`, combinación de una pieza ancla visual con bloques compactos de datos). Evitar celdas uniformes del mismo peso.

### Espacio en blanco y escala espacial
- Tratar el espacio negativo como elemento estructural activo, no como espacio "vacío a rellenar".
- Mantener una escala espacial consistente basada en múltiplos de `4px` / `8px`.
- Separación generosa entre secciones (`py-20` a `py-32` en desktop) y padding interno coherente con la jerarquía del contenedor.
- Evitar envolver cada sección dentro de una caja con borde si el ritmo tipográfico y una línea divisoria sutil (`border-t`) resuelven la separación con mayor limpieza.

### Micro-interacciones y movimiento físico
- Usar **dinámica física (resortes / springs suaves)** o curvas de desaceleración naturales (`cubic-bezier(0.16, 1, 0.3, 1)`), evitando transiciones `linear` o `transition-all` genéricas.
- Referencia para Motion / Framer Motion: resortes amortiguados sin rebote caricaturesco (ej. `type: "spring", stiffness: 320, damping: 30, mass: 0.8`).
- Animar exclusivamente propiedades compuestas por GPU (`transform`, `opacity`). Evitar animar `width`, `height`, `top`, `left` o `box-shadow` en interacciones frecuentes.
- Mantener duraciones rápidas y funcionales (`150ms–250ms` para micro-interacciones; `300ms–500ms` para entradas de layout).
- Respetar obligatoriamente `prefers-reduced-motion: reduce`.

---

## 5. Checklist de verificación pre-entrega

Antes de dar una pantalla o componente por terminado, verificar:

- [ ] No existe ningún degradado violeta/índigo en fondo oscuro ni brillo neón decorativo.
- [ ] No hay grids de 3 tarjetas idénticas sin diferenciación jerárquica.
- [ ] Todo el copy es específico del dominio (cero frases genéricas de plantilla IA).
- [ ] La paleta usa una sola familia neutra y como máximo 1 color de acento funcional.
- [ ] Las superficies se separan con bordes de 1px (`border-white/10` / `border-neutral-200`) y contraste tonal, sin `drop-shadow` pesado.
- [ ] Los radios son consistentes y no abusan de `rounded-2xl` / `rounded-3xl`.
- [ ] Los títulos usan `tracking-tight` y los párrafos respetan `max-w-prose`.
- [ ] Las cifras y tablas usan `tabular-nums`.
- [ ] Las transiciones usan curvas suaves o springs, animan solo `transform`/`opacity` y contemplan `prefers-reduced-motion`.
- [ ] Todos los controles interactivos tienen estados claros de `hover`, `active`, `disabled` y `focus-visible`.
