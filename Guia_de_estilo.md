# Guía de Estilo

Esta guía define los estándares visuales, cromáticos, tipográficos y de espaciado de **Adalid Tracker**. La estética se inspira directamente en la **interfaz clásica de World of Warcraft** (ventanas de personaje, paneles de piedra oscura, marcos metálicos en oro viejo y botones carmesí de Blizzard), combinada con los acentos arcanos del logotipo de marca.

---

## 1. Sistema de Color (Paleta Clásica de World of Warcraft)

### Fondos y Marcos de Ventana (UI Oscura Clásica)

| Token              | Muestra / Descripción       | HEX       | Uso en la interfaz                                                 |
| :----------------- | :-------------------------- | :-------- | :----------------------------------------------------------------- |
| `--bg-main`        | Obsidiana / Carbón Profundo | `#0D0E12` | Fondo base de la aplicación y área exterior del visor.             |
| `--bg-panel`       | Piedra Oscura WoW           | `#1A1C23` | Fondo principal de ventanas, paneles laterales del HUD y tarjetas. |
| `--bg-panel-inner` | Gris Pizarra Oscuro         | `#252832` | Contenedores internos, ranuras de equipo vacías, inputs y tablas.  |
| `--border-frame`   | Bronce / Hierro Envejecido  | `#5C4B32` | Marcos exteriores de ventanas y bordes estructurales de paneles.   |
| `--border-subtle`  | Gris Metálico               | `#3A3F4D` | Separadores internos, bordes de celdas e inputs en reposo.         |

### Colores de Interacción y Marca (Blizzard Classic + Logo)

| Token                   | Muestra / Descripción | HEX       | Uso en la interfaz                                                                           |
| :---------------------- | :-------------------- | :-------- | :------------------------------------------------------------------------------------------- |
| `--color-gold-wow`      | Oro Clásico Blizzard  | `#FFD100` | Títulos de ventana, nombres de sección, etiquetas destacadas y texto de botones principales. |
| `--color-gold-brand`    | Oro Metálico (Logo)   | `#D4AF37` | Resaltado de marcos activos, iconos del HUD y detalles heráldicos.                           |
| `--color-btn-red`       | Carmesí Blizzard      | `#7A1414` | Fondo de botones principales de acción (_Iniciar sesión_, _Sincronizar_, _Guardar_).         |
| `--color-btn-red-hover` | Rojo Intenso Hover    | `#9E1B1B` | Estado `:hover` en botones principales de acción.                                            |
| `--color-arcane`        | Azul Arcano (Logo)    | `#29B6F6` | Barra de experiencia/progreso, enlaces interactivos y estado _focus_.                        |

### Colores Semánticos y Rareza de Equipo (WoW Item Quality)

Para listas de _Best In Slot (BiS)_, monturas, mascotas y estado del sistema se respetan los códigos de color nativos del juego:

| Token                 | Muestra / Descripción | HEX       | Uso en la interfaz                                                  |
| :-------------------- | :-------------------- | :-------- | :------------------------------------------------------------------ |
| `--quality-common`    | Blanco Hueso (Común)  | `#FFFFFF` | Texto principal, estadísticas y objetos comunes.                    |
| `--quality-uncommon`  | Verde Poco Común      | `#1EFF00` | Objetos poco comunes, progreso completado y estado de éxito/online. |
| `--quality-rare`      | Azul Raro             | `#0070DD` | Objetos raros y mazmorras heroicas.                                 |
| `--quality-epic`      | Púrpura Épico         | `#A335EE` | Equipo épico de banda / Míticas+ y piezas _Best In Slot_.           |
| `--quality-legendary` | Naranja Legendario    | `#FF8000` | Objetos legendarios, logros destacados y avisos de advertencia.     |
| `--text-muted`        | Gris Chatarra (Pobre) | `#9D9D9D` | Textos secundarios, descripciones y elementos aún no obtenidos.     |
| `--status-error`      | Rojo Alerta           | `#FF3333` | Errores de validación en formularios, fallo de API o error 404.     |

---

## 2. Tipografía

Se emplea una combinación de dos familias tipográficas de **Google Fonts** para evocar la interfaz de fantasía de Blizzard manteniendo una lectura limpia de datos:

- **Tipografía de Títulos (`--font-display`):** **Cinzel** (pesos `600 SemiBold` y `700 Bold`)
  - _Uso:_ Encabezados de ventana (`H1`, `H2`), nombres de secciones del HUD y títulos de modales. Refleja el estilo clásico de los rótulos de _World of Warcraft_ y del logotipo.
- **Tipografía de Interfaz y Cuerpo (`--font-sans`):** **Inter** (pesos `400 Regular`, `500 Medium` y `600 SemiBold`)
  - _Uso:_ Textos descriptivos, botones, formularios, filtros, tablas de progreso y listados de colecciones.

### Escala Tipográfica

| Nivel                       | Familia | Tamaño (`rem` / `px`) | Peso  | Altura de línea (`line-height`) |
| :-------------------------- | :------ | :-------------------- | :---- | :------------------------------ |
| **H1 (Título de vista)**    | Cinzel  | `2rem` (`32px`)       | `700` | `1.2`                           |
| **H2 (Título de panel)**    | Cinzel  | `1.5rem` (`24px`)     | `600` | `1.3`                           |
| **H3 (Subtítulo / Bloque)** | Inter   | `1.125rem` (`18px`)   | `600` | `1.4`                           |
| **Body (Texto base)**       | Inter   | `1rem` (`16px`)       | `400` | `1.5`                           |
| **Small / Etiquetas HUD**   | Inter   | `0.875rem` (`14px`)   | `500` | `1.4`                           |
| **Caption / Metadatos**     | Inter   | `0.75rem` (`12px`)    | `400` | `1.3`                           |

---

## 3. Sistema de Espaciado y Retícula (Grid)

Todos los márgenes, rellenos (_paddings_) y separaciones (_gaps_) siguen una **escala base de `8px`** (con paso fino de `4px` para micro-componentes):

- `--space-xs`: `4px` (separación entre icono de objeto/logro y su etiqueta)
- `--space-sm`: `8px` (espaciado interno en ranuras de equipo o filtros)
- `--space-md`: `16px` (separación estándar entre campos de formulario y tarjetas internas)
- `--space-lg`: `24px` (_padding_ interno de paneles principales del HUD)
- `--space-xl`: `32px` (separación entre bloques principales)
- `--space-2xl`: `48px` (márgenes exteriores de sección)

### Estructura de Layout (HUD Desktop)

- **Ancho máximo de contenedor:** `1440px` centrado.
- **Distribución HUD:** Diseño en 3 zonas verticales (columna izquierda de coleccionismo `220px`, visor central de Armería flexible `1fr`, columna derecha de progreso `220px`), barra superior persistente (`72px` de alto) y barra inferior de navegación rápida (`64px` de alto).

---

## 4. Componentes Base y Estándares de Interacción

- **Bordes y Radios (`border-radius`):**
  - **Botones e Inputs:** `6px` (acabado sólido y clásico tipo panel de juego).
  - **Paneles y Ventanas HUD:** `8px` con borde doble o marco metálico de `1.5px solid var(--border-frame)`.
  - **Ranuras de equipo / Iconos de colección:** `4px` con borde coloreado según la rareza del objeto (`--quality-epic`, `--quality-rare`, etc.).
  - **Avatar de usuario / Perfil activo (HUD superior derecho):** `50%` (circular) con marco dorado de `2px solid var(--color-gold-brand)`.
- **Botones:**
  - **Primario (Estilo Blizzard):** Fondo `--color-btn-red` (`#7A1414`), borde `1px solid var(--color-gold-brand)`, texto en `--color-gold-wow` (`#FFD100`) en negrita (`600`), altura mínima de `40px`.
  - **Secundario / Pestañas HUD:** Fondo `--bg-panel-inner`, borde `1px solid var(--border-frame)`, texto `--quality-common`. En `:hover`, el borde cambia a `--color-gold-wow`.
- **Campos de Formulario (`Inputs`):**
  - Fondo `--bg-panel-inner`, borde `1px solid var(--border-subtle)`, altura `42px`.
  - **Estado Focus:** Borde `1.5px solid var(--color-arcane)`.
  - **Estado Error:** Borde `1.5px solid var(--status-error)` acompañado de mensaje explicativo debajo en color `#FF3333`.
