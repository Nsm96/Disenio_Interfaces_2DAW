# (Documento en proceso para la segunda entrega)

---

# Feature Prioritization

Para definir el alcance realista de la primera versión funcional (**MVP / v1.0**) del proyecto, se ha aplicado la técnica de priorización **MoSCoW**, evaluando tanto el valor aportado al jugador de _World of Warcraft_ como la viabilidad técnica de los endpoints públicos de la **Blizzard Battle.net API**.

---

## 1. Must Have (Imprescindibles para el MVP v1.0)

Funcionalidades nucleares sin las cuales la aplicación no cumple su propósito principal:

- **Autenticación y gestión de usuarios:** Registro, inicio de sesión, cierre de sesión y edición básica de perfil.
- **Vinculación con Battle.net / Sincronización de personajes:** Conexión con la API de Blizzard para importar y gestionar la lista de personajes (_Alters_) del usuario y seleccionar el personaje activo.
- **Dashboard principal (Armería / HUD):** Vista central del personaje activo con su equipo equipado, estadísticas clave y navegación unificada.
- **Indicador de sesión y perfil activo (HUD superior derecho):** Componente circular tipo minimapa que muestra el avatar y nombre del usuario/personaje activo (o estado de _Invitado_) para garantizar claridad de navegación en todo momento.
- **Buscador público y Modo Invitado:** Búsqueda de personajes por nombre y reino para consultar perfiles públicos en modo solo lectura sin necesidad de registro.
- **Seguimiento de Coleccionismo (Monturas, Mascotas y Transfiguraciones):** Listado de elementos obtenidos y pendientes mediante los datos de colección de la API, con filtros básicos por estado o hueco de equipo (_slot_).
- **Progreso PvE (Míticas+ y Bandas):** Consulta de puntuación de Míticas+, mejores tiempos por mazmorra y avance de jefes en bandas actuales.
- **Planificador Best In Slot (BiS):** Herramienta para definir y visualizar el equipo objetivo por ranura, sincronizando las piezas ya obtenidas por el personaje.

---

## 2. Should Have (Importantes, pero no bloqueantes)

Funcionalidades que aportan gran valor a la experiencia de usuario y se incluirán si los tiempos de desarrollo de la v1.0 lo permiten:

- **Panel de Logros detallado:** Consulta de logros completados y pendientes filtrables por categoría y expansión.
- **Filtros avanzados en colecciones:** Filtrado por fuente de obtención (banda, reputación, tienda, profesión) y barra de búsqueda instantánea dentro de cada catálogo.
- **Control de privacidad del perfil:** Opciones en _Config. Perfil_ para ocultar personajes secundarios o marcar el perfil como privado frente al buscador público.

---

## 3. Could Have (Deseables para futuras versiones / v2.0)

Mejoras estéticas o secundarias que enriquecen la interfaz pero quedan fuera del alcance obligatorio del TFG:

- **Visor 3D interactivo del modelo del personaje:** Sustituir el render estático de la Armería por un modelo 3D navegable con controles de rotación, centrado y zoom en tiempo real.
- **Widget de Subasta Negra (Black Market Auction House):** Panel informativo con los objetos activos del día mediante integración con APIs comunitarias externas.
- **Exportación/Importación de listas BiS:** Compartir configuraciones de equipo óptimo mediante enlaces o cadenas de texto (estilo _Raidbots / Wowhead_).
- **Sección de Patch Notes:** Registro histórico visual de actualizaciones dentro de la propia interfaz.

---

## 4. Won't Have (Descartadas en esta versión)

Funcionalidades evaluadas inicialmente y descartadas de forma deliberada:

- **Seguimiento automatizado de "La Gran Cámara" (_The Great Vault_):** **Descartada** tras analizar la documentación oficial de la API de Blizzard, ya que no expone de forma pública ni fiable el progreso semanal de las ranuras desbloqueadas ni las recompensas pendientes de recoger. Se sustituyó por el planificador _Best In Slot (BiS)_.
- **Contador de Resets Semanales:** **Descartado** tras evaluar su utilidad real frente a su coste de mantenimiento por regiones y cambios horarios; se sustituyó ese espacio superior derecho del HUD por el **Indicador de sesión / Avatar del usuario** para mejorar la orientación al cambiar entre _Alters_ o consultar perfiles públicos.
- **Simulación de DPS / Estadísticas en tiempo real:** Fuera de alcance por requerir motores de simulación externos pesados (_SimulationCraft_) y quedar fuera del objetivo de seguimiento y coleccionismo de la web.
- **Mensajería o chat social entre usuarios:** No aporta valor diferencial frente a herramientas nativas de Battle.net o Discord.
