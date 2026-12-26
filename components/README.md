# Catálogo de Componentes (`components/`)

Índice central de componentes `.tsx` reutilizables y ya saneados bajo las reglas de [`../DESIGN_RULES.md`](../DESIGN_RULES.md). El objetivo es guardar únicamente piezas limpias, desacopladas y listas para copiar en proyectos nuevos sin arrastrar estilos genéricos.

## Índice de componentes

| Nombre del componente | Dependencias | Fuente original | Caso de uso |
| :--- | :--- | :--- | :--- |
| *`[Ejemplo] MinimalNavbar` (`minimal-navbar.tsx`)* | *`lucide-react`, `clsx`, `tailwind-merge`* | *Adaptado de `21st.dev` / propio* | *Barra de navegación fija con borde hairline de 1px y un único CTA de acento (eliminar esta fila al añadir el primer componente real).* |

<!--
Copia esta fila al agregar un componente nuevo:
| `NombreComponente` (`nombre-componente.tsx`) | `dependencia-1`, `dependencia-2` | `21st.dev` / `reactbits.dev` / `magicui.design` / Propio | Descripción concisa de cuándo y dónde usarlo |
-->

---

## Convenciones para agregar componentes

1. **Nomenclatura:** archivo en `kebab-case.tsx` (ej. `bento-grid.tsx`) con exportación nombrada en `PascalCase` (ej. `export function BentoGrid`).
2. **Saneamiento obligatorio contra `DESIGN_RULES.md`:**
   - Reemplazar colores fijos, degradados decorativos y `drop-shadow` por tokens neutros + 1 acento y bordes de 1px (`border-white/10` o `border-neutral-200`).
   - Normalizar radios (`rounded-md` / `rounded-lg`) evitando `rounded-2xl` por defecto.
   - Respetar `prefers-reduced-motion` si incluye animaciones.
3. **API limpia y extensible:**
   - Tipado estricto en TypeScript (sin `any`).
   - Aceptar `className?: string` para composición externa.
   - Sin datos hardcodeados con copy de relleno genérico; exponer props o `children`.
4. **Cabecera mínima en cada archivo `.tsx`:**

```tsx
/**
 * @component NombreComponente
 * @source 21st.dev | reactbits.dev | magicui.design | propio
 * @dependencies motion, lucide-react
 * @usage Breve descripción de caso de uso y variantes soportadas.
 */
```
