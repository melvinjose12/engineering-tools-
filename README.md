# Engineering Tools — piloto v0.5
PWA estática sin dependencias, sin cuenta ni servidor de datos. 46 calculadoras preliminares (34 previas y 12 nuevas). No es software de diseño certificado. No introducir archivos confidenciales en el repositorio público.

## Actualizar / publicar
Reemplazar los nueve archivos de la raíz del repositorio (no subir el ZIP ni su carpeta). GitHub Pages conserva la configuración main / (root). Comprobar Actions y abrir la URL. Recargar con conexión y comprobar v0.5 y 46 de 46 herramientas; si la versión antigua persiste, cerrar y volver a abrir la app con conexión, o actualizar desde Safari. Verificar modo avión después de cargar la versión nueva. La caché puede ser eliminada por iOS.

## Novedades históricas v0.3
- Conductores: AWG y kcmil/mm², ampacidad corregida con factores ingresados, paralelos, ocupación circular de ductos hasta tres grupos de cables, verificación térmica adiabática.
- Protecciones: corriente de diseño por carga continua, falla trifásica radial con impedancias de fuente, transformador y alimentador, comparación de capacidad interruptiva y SCCR.
- Calidad de energía: triángulo de potencia y desviación de tensión respecto a tolerancia ingresada.
- Se conservan las 12 calculadoras de v0.2 y el nombre Engineering Tools.

## Referencias y límites
- NFPA 70 (NEC): referencias generales 110.9/110.10, 110.14(C), 210.19/210.20, 215.2/215.3, 240, 310 y cap. 9 tabla 1. Confirmar edición y aplicación local. Las ampacidades y factores se ingresan manualmente desde una fuente autorizada: no se incluyen tablas completas ni selección automática. El criterio de ampacidad frente a carga multiplicada después de factores es conservador, no reproduce todas las reglas y excepciones.
- Schneider Electric, Electrical Distribution Fundamentals Design Guide, Load Planning: https://productinfo.se.com/0100db2301_elecdistfunddesignguide/0100db2301-electrical-distribution-fundamentals-design-guide/English/0100DB2301%20Electrical%20Distribution%20Fundamentals%20Design%20Guide%20%28bookmap%29_DD00648155.xml/%24/LoadPlanning-A48A0BDD
- Galco, NEC Chapter 9 conduit fill: https://rdgateway.galco.com/engineering-calculators/conduit-fill-calculator
- Modelo adiabático I²t = (kS)² para despeje hasta 5 s; k debe verificarse para material, aislamiento y temperaturas.
- Falla radial simétrica: suma compleja de impedancias por fase referidas a BT, tensión nominal, sin aportes adicionales. No es un cálculo completo IEC 60909 ni estudio de coordinación/arc flash.

## Validación histórica v0.3
Pruebas Node.js: sintaxis de los tres JS, ejecución de las 22 calculadoras con valores por defecto, comparación de casos numéricos y rechazo de entradas inválidas. Pendiente prueba real de navegador/iPhone, modo offline y validación independiente de ingeniería. No hay historial, sincronización, ni selección de protecciones o conductores automática. Cada herramienta muestra fórmulas y limitaciones; no utilizar resultados como aprobación de seguridad o cumplimiento.

## v0.3.1 — actualización de menú
22 calculadoras originales conservadas. Archivos JS y CSS con nombres versionados; contador generado a partir de los módulos reales y conteo de resultados de búsqueda. Service worker con actualización de navegación en línea y respaldo offline. Subir todos los archivos del ZIP a la raíz; los archivos app.js, calculators.js y style.css antiguos pueden permanecer sin uso. Si se muestra la versión anterior, recargar en línea o limpiar datos del sitio y reinstalar el acceso directo.

## v0.4 — 34 herramientas
Se mantienen las 22 anteriores. Se añaden seis herramientas de transformadores (dimensionamiento, N−1, reparto por impedancias con igual X/R, eficiencia, proyección, evaluación teórica de taps) y seis de generadores y UPS (dimensionamiento, reparto activo, reserva N−1, dimensionamiento UPS, autonomía y banco de baterías). Cada una usa modelos simplificados y expone hipótesis y límites. No son selección definitiva ni instrucciones de montaje. Para taps, bancos, operación paralela, generadores y UPS, contrastar con manuales y curvas del fabricante. No se han incorporado nuevas tablas normativas.

Favoritos e historial manual: almacenamiento local del navegador, hasta 100 cálculos guardados, con fecha, entradas, resultados resumidos y versión. Al abrir un cálculo se recalcula con la versión actual; no equivale a un informe inmutable. Sin sincronización ni copia de seguridad; borrar datos del sitio puede eliminarlos. Evitar información sensible. Para actualización subir los 9 archivos de la raíz y verificar v0.4 y 34 de 34 herramientas. Archivos JS/CSS versionados y caché nueva. No eliminar archivos antiguos mientras existan clientes con versiones anteriores.

Pruebas v0.4: Node.js, 34 ejemplos, 12 comparaciones numéricas y 3 casos inválidos. Prueba de interfaz aislada en Chromium (390 px, almacenamiento simulado); navegación local HTTP/file bloqueada por políticas del entorno. Pendiente verificación en GitHub Pages, persistencia real en Safari y modo offline en iPhone.

## v0.5 — 46 herramientas
Se conservan los 34 módulos y sus identificadores, las claves de favoritos e historial, y se versionan JS, CSS y caché. Nuevas herramientas:
- Calidad de energía (7): espectro de corriente (órdenes 2–50, lista orden:amperios), comparación manual de límites IEEE 519, Isc/IL, resonancia paralela, evaluación de etapas de capacitores, reducción RMS armónica teórica, eventos de tensión. Los órdenes ausentes no se estiman; introducir mediciones simultáneas de una fase. Ejemplo: `5:30; 7:40`.
- Medición eléctrica (5): evaluación de relación CT, relación PT fase-neutro o línea-línea, caída fasorial de PT, comparación del burden complejo con rango declarado, multiplicador de medidor.

Referencias: IEEE 519-2022 (https://standards.ieee.org/ieee/519/10677/) establece el PCC como punto de aplicación de límites. Los límites deben introducirse manualmente según norma aplicable; no se incluyen tablas automáticas ni se certifica cumplimiento. Schneider Electric, selección de CT/VT y verificación de burden y precisión: https://www.se.com/us/en/faqs/FA335683/. Para resonancia, modelo aproximado ideal h = √(Scc/Qc); requiere estudio específico. La reducción armónica RMS no equivale a la corriente nominal de un filtro activo.

Pruebas v0.5: sintaxis JS, ejecución de los 46 ejemplos, 56 aserciones (34 comparaciones de regresión, 1 verificación de IDs únicos, 13 verificaciones numéricas nuevas, 8 entradas inválidas); prueba aislada de interfaz Chromium 390 px con los 46 botones, búsqueda, favoritos y recuperación de un cálculo de espectro usando almacenamiento simulado. Navegación a origen de prueba bloqueada por el entorno: no se comprobó la instalación real del service worker ni persistencia real tras recargar, ni Safari/iPhone. Pendiente validación profesional independiente.

Para actualizar subir los nueve archivos a la raíz, conservar archivos anteriores si hay clientes antiguos, esperar que Actions termine y verificar v0.5 y 46 de 46 herramientas. Recargar con conexión; no borrar datos del sitio sin respaldar los cálculos guardados.
