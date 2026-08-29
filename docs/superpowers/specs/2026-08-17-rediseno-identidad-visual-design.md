# Rediseño de identidad visual — Web Luz Creativa

**Fecha:** 2026-08-17
**Estado:** Aprobado por el usuario, pendiente de plan de implementación

## Contexto

La web actual de Luz Creativa (`index.html` + `styles.css`) usa un estilo "tech" oscuro: fondo casi negro, gradiente de tres colores muy saturado (cian `#00e5ff` / violeta `#7c5cfa` / magenta `#ff2fe6`), y un símbolo de marca basado en un prisma/diamante geométrico (ver `logo-simbolo.png`, favicon, y los iconos con `clip-path` facetado en `.pillar-icon`).

El usuario lo describe como "muy cargado" y con "colores muy fuertes". Quiere:
- Mantener el "rollo tecnológico" pero en versión minimalista
- Un símbolo de marca centrado en la idea de **creatividad**, no de piedra/diamante
- **No** tocar la estructura de contenido (secciones, copy, jerarquía) — solo la piel visual

Este documento cubre únicamente el rediseño visual. La sección "Proyectos" (clientes) añadida previamente se conserva tal cual, solo hereda la nueva piel.

## Decisiones validadas con el usuario

Todas las siguientes se validaron con mockups visuales durante el brainstorming (ver `.superpowers/brainstorm/` de esta sesión si se conservan los archivos).

1. **Dirección general:** clara minimalista (opción B de 3: oscura / clara / híbrida)
2. **Color de acento:** marino clásico `#1c2e52` (elegido entre 3 variantes de marino tras pedir "azul marino, más oscuro" sobre las opciones iniciales de terracota/verde-azulado/índigo/ámbar)
3. **Símbolo de marca:** "Nodos conectados" — tres puntos de distinto tamaño unidos por líneas finas, asimétrico a propósito (elegido entre 4 conceptos: chispa, trazo, órbita, nodos conectados)
4. **Tipografía:** se mantiene la pareja actual, Space Grotesk (títulos) + Inter (texto) — no se explora alternativa

## Paleta de color (nuevos valores de `:root` en `styles.css`)

| Token | Valor actual | Valor nuevo | Uso |
|---|---|---|---|
| `--bg` | `#10151b` | `#faf9f6` | Fondo de página (papel cálido, no blanco puro) |
| `--bg-2` | `#171f27` | `#f3f1ea` | Fondo de secciones alternas si se necesitan |
| `--surface` | `#1a222c` | `#ffffff` | Fondo de tarjetas |
| `--surface-2` | `#212b37` | `#f5f4ef` | Hover / superficie elevada |
| `--line` | `#2a3542` | `#e5e2da` | Bordes hairline |
| `--text` | `#f4f7fa` | `#14181d` | Texto primario |
| `--text-muted` | `#9aa9b6` | `#5a5f68` | Texto secundario |
| `--text-faint` | `#64727e` | `#8a8f96` | Texto terciario / microcopy |
| `--accent` | `#00e5ff` | `#1c2e52` | Único acento — botones, subrayados, detalles |
| `--accent-2` | `#ff2fe6` | *(eliminado)* | Ya no hay segundo acento de color |
| `--accent-3` | `#7c5cfa` | *(eliminado)* | Ya no hay tercer acento de color |
| `--ink` | `#071014` | `#ffffff` | Texto sobre fondos de acento (botón marino → texto blanco) |
| `--gradient` | gradiente 3 colores | *(eliminado)* | Sustituido por color plano `--accent` |
| `--gradient-btn` | gradiente 2 colores | *(eliminado)* | Botón primario pasa a `background: var(--accent)` |
| `--gradient-soft` | gradiente translúcido | *(eliminado)* | Ya no hay fondos con manchas de color |
| `--shadow` / `--shadow-2` | sombras teñidas de cian/magenta | sombra neutra suave (ej. `0 12px 32px -16px rgba(20,24,29,.12)`) | Hover de tarjetas y botón primario |

Un único acento usado con moderación — no se cicla entre varios colores para distinguir elementos.

## Símbolo — Nodos conectados

Tres puntos de tamaño desigual conectados por líneas finas, formando un triángulo irregular (sin la simetría de facetas del prisma actual). Debe funcionar:
- Como marca aislada a tamaños pequeños (favicon 32px, 192px, apple-touch-icon)
- Junto al wordmark "Luz Creativa" en el header (sustituye a `logo-simbolo.png`)
- En `og:image` (banner de compartir en redes)

Color: trazo y puntos en `--accent` (marino) sobre fondo claro; para el favicon puede necesitar una variante en blanco/negro si el fondo del navegador lo exige.

**Fuera de alcance de este documento:** el diseño final del SVG del símbolo (proporciones exactas, grosor de línea) se resuelve durante la implementación como un artefacto SVG, iterando visualmente si hace falta.

## Elementos decorativos a rediseñar

Estos elementos refuerzan hoy el concepto "prisma/diamante" y deben alinearse con la nueva identidad:

- **`.mesh-orb`** (degradado radial reactivo al ratón en el hero, `main.js` gestiona `--mx`/`--my`): se elimina o se reduce a una presencia casi imperceptible en gris/marino muy tenue. Si se elimina el elemento, revisar `main.js` para quitar el listener de mousemove asociado si ya no tiene efecto visible.
- **`.hero-grid`** (rejilla técnica de fondo): se mantiene pero en gris muy claro sobre `--bg`, opacidad reducida.
- **`.pillar-icon`** (iconos de la sección "Por qué Luz Creativa" con `clip-path: polygon(...)` hexagonal tipo faceta): se sustituyen por un contenedor circular simple o el icono en línea sin fondo facetado.
- **`.kicker::before`** (triángulo antes de cada etiqueta de sección, `clip-path: polygon(50% 0%, 100% 100%, 0% 100%)`): se cambia por un punto simple (`border-radius: 50%`), coherente con el símbolo de nodos.
- **`.service-card` / tarjetas de "Proyectos"**: pasan de fondo oscuro (`--surface` oscuro) + sombra teñida a fondo blanco + borde hairline + sombra neutra en hover.
- **`.chip`** (hero): revisar contraste sobre fondo claro; borde y texto en tonos neutros, no fondo oscuro traslúcido.
- **`.contact-email`** (texto grande degradado): pasa de `background: var(--gradient)` con `background-clip: text` a color plano `--accent`.

## Componentes que no cambian de estructura, solo de color

Header, nav, botones (`.btn-primary`, `.btn-ghost`), proceso (`.process-list`), FAQ (`.faq-*`), footer — mantienen su HTML y layout actuales; solo heredan los nuevos tokens de color. `.btn-primary` pasa de `background: var(--gradient-btn)` a `background: var(--accent)` con texto blanco (`--ink: #ffffff`).

## Assets a regenerar

- `logo-simbolo.png` (símbolo actual, usado en favicon, header, footer, hero, `og:image`) → nuevo símbolo de nodos conectados, en varios tamaños (32, 192, apple-touch-icon)
- `og-image.jpg` → banner con la nueva paleta e identidad
- `luz-creativa-netlify.zip` → regenerar tras implementar, para que quede listo para desplegar (ya establecido como flujo manual, ver conversación previa)

## Fuera de alcance

- No se cambia la estructura de secciones ni el copy
- No se cambia la tipografía
- No se toca la sección "Proyectos" más allá de heredar los nuevos colores
- No se añade modo oscuro/claro alternable — sigue siendo un único tema (ahora claro en vez de oscuro)
- No se rediseñan las webs de los clientes (Gestperu, RVFC, Nomad Tribe) — solo la web propia de Luz Creativa

## Notas para el plan de implementación

- No hay repositorio git en `Web Luz Creativa/` ni en el directorio padre `LUZ CREATIVA/` — no hay commit automático de este spec ni de los cambios posteriores, salvo que el usuario pida inicializar uno.
- El servidor de preview local (`.claude/launch.json`, entrada `luz-creativa-web`) requiere `python`, que no está disponible como ejecutable real en esta máquina (solo el stub de Microsoft Store) — para verificar visualmente se ha usado un servidor estático mínimo en PowerShell (`HttpListener`) como alternativa, más el `WebFetch`/lectura de página como respaldo cuando el panel del navegador no está visible.
