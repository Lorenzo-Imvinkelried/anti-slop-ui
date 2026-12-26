# SITES_REFERENCE.md — Referencias Anti-AI Slop

Catálogo curado de librerías de componentes, generadores con criterio de sistema de diseño y repositorios de auditoría visual. Usar estas fuentes como materia prima en lugar de dejar que el agente improvise patrones visuales genéricos.

---

## 1. Componentes y efectos

| Herramienta | URL | Qué extraer | En qué tipo de proyecto usarla |
| :--- | :--- | :--- | :--- |
| **21st.dev** | [21st.dev](https://21st.dev/) | Bloques y componentes modernos listos para producción (estilo Shadcn/Tailwind), patrones de navegación, pricing, tablas, inputs y héroes con acabado profesional. | SaaS, dashboards, aplicaciones web en React/Next.js y landing pages técnicas que necesiten acelerar sin sacrificar detalle visual. |
| **React Bits** | [reactbits.dev](https://reactbits.dev/) | Textos con animaciones tipográficas, micro-componentes interactivos y fondos dinámicos en React que rompen la rigidez de las plantillas estáticas. | Portfolios creativos, sitios de producto con personalidad editorial/interactiva y secciones hero donde la tipografía sea protagonista. |
| **Magic UI** | [magicui.design](https://magicui.design/) | Micro-interacciones pulidas, Bento grids avanzados, marquees, botones táctiles y transiciones pensadas para conversión y storytelling visual. | Landing pages de alto impacto, lanzamientos de producto, páginas de marketing SaaS y showcases de funcionalidades. |
| **Paper Shaders** | [paper.design](https://paper.design/) | Shaders WebGL configurables, texturas orgánicas y gradientes fluidos personalizables que reemplazan los gradientes CSS planos y clichés. | Fondos de hero de estudio, identidad visual diferencial para productos de diseño/creativos y portadas editoriales (usar con moderación y control de rendimiento). |

---

## 2. Generadores y sistemas

| Herramienta | URL | Qué extraer | En qué tipo de proyecto usarla |
| :--- | :--- | :--- | :--- |
| **Superdesign** | [superdesign.dev](https://superdesign.dev/) | Exploraciones de interfaz con dirección artística definida, composiciones asimétricas y variaciones visuales alejadas de los clichés estándar de los LLM. | Fase de ideación visual, definición de dirección estética inicial para landings, productos nuevos o rediseños completos. |
| **Motiff AI** | [motiff.com](https://motiff.com/) | Estructuras orientadas a producción basadas en sistemas de diseño reales, auto-layout consistente, tokens y refinamiento granular por elemento. | Aplicaciones complejas, plataformas B2B/SaaS y proyectos donde el diseño debe escalar a múltiples pantallas manteniendo consistencia de sistema. |
| **UXMagic** | [uxmagic.ai](https://uxmagic.ai/) | Flujos multipantalla coherentes, arquitectura responsive con lógica real de espaciado y exportación directa hacia Figma o código React. | MVPs multipantalla, flujos de onboarding, aplicaciones web responsivas y prototipado rápido con continuidad entre pantallas. |

---

## 3. Auditoría y reglas

| Herramienta | URL | Qué extraer | En qué tipo de proyecto usarla |
| :--- | :--- | :--- | :--- |
| **Impeccable** | [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Reglas open-source (+60 criterios) para auditar sitios web, detectar patrones que delatan generación por IA y guiar su corrección sistemática. | Revisión de calidad (QA visual) en cualquier proyecto web generado o asistido por IA antes de pasar a producción. |
| **Avoid AI Design** | [github.com/funboy322/avoid-ai-design](https://github.com/funboy322/avoid-ai-design) | Skill y conjunto de restricciones visuales listas para instalar en Cursor o Claude Code que bloquean colores, sombras, layouts y copy genéricos durante la generación. | Cualquier proyecto nuevo desarrollado con agentes de código (Cursor, Claude Code, Windsurf) como capa preventiva de diseño. |
| **Agensi Anti-Slop Web Design** | [agensi.io/skills/anti-slop-web-design](https://www.agensi.io/skills/anti-slop-web-design) | Paquete de instrucciones orientado a forzar direcciones estéticas concretas (editorial, industrial o minimalista) con personalidad visual propia. | Sitios de marca, agencias, estudios, productos de autor y proyectos donde diferenciarse visualmente es prioritario. |

---

## Criterio de integración (evitar "Franken-UI")

Extraer recursos de múltiples fuentes sin unificarlos produce inconsistencia. Al incorporar cualquier bloque de estas plataformas:

1. **Adaptar tokens primero:** sustituir colores, familias tipográficas, bordes y radios del componente original por los tokens del proyecto definidos según [`DESIGN_RULES.md`](./DESIGN_RULES.md).
2. **Un protagonista por vista:** no apilar un shader complejo de Paper + texto animado de React Bits + 4 micro-interacciones de Magic UI en el mismo viewport. Elegir **1 efecto focal** por pantalla y mantener el resto estructural y quieto.
3. **Controlar peso y rendimiento:** verificar dependencias externas, tamaño de bundle y fallback con `prefers-reduced-motion` antes de registrar el componente en [`components/README.md`](./components/README.md).
