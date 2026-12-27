# Historial de cambios (Changelog)

Todas las versiones notables de **JhOhm** se documentan en este archivo.

## [v1.4.0] - 2026-12-26

### Escáner de Esquemáticos 100 % Offline (Linux, Windows y Android)
- **Conversión Imagen → Circuito en el dispositivo:** detección automática de componentes, terminales y lectura OCR de valores mediante modelos neuronales FP16 embebidos, sin conexión a internet ni servidores externos.
- **Revisión y edición interactiva:** recorte, rotación 90°, vista de redes/uniones/OCR, edición o añadido de símbolos y **unión manual de 2 pines (`🔗 Unir 2 pines`)** antes de insertar al lienzo o netlist SPICE.

### Tutores Interactivos de Amplificadores (MOSFET y BJT)
- **🎓 Tutor MOSFET (`📖 Solución`, `🎓 Paso a paso`, `✏ Quiz` y `🛠 Diseñar / Síntesis`):** resolución simbólico-numérica completa (Thévenin, punto Q, saturación/tríodo/corte, modelo híbrido-π, ganancia, impedancias y polos/Bode), ejercicios guiados, exportación Markdown y **Asistente de Diseño Inverso** con valores comerciales E24/E12, verificación SPICE real y carga directa al lienzo.
- **🎓 Tutor BJT:** análisis paso a paso para 9 topologías (activa, saturación y corte), modelo híbrido-π, efecto Miller, ejercicios guiados y modo Quiz.
- **Informe de Laboratorio HTML / PDF:** casilla opcional para anexar el desarrollo paso a paso del Tutor MOSFET/BJT con diagrama SVG híbrido-π.

### Motor SPICE y Librería de Componentes
- **Análisis de ruido espectral (`.noise`):** densidad espectral de ruido (térmico en resistores y MOSFETs, disparo en diodos y BJTs), ruido RMS integrado y desglose por componente.
- **Temperatura de simulación (`.temp` y `.step temp`):** modelado térmico de semiconductores y barridos de temperatura.
- **Nuevos dispositivos y bloques en `📚 Librería IC`:** acoplamiento magnético / transformadores (`K` / `TRAFO`), interruptor controlado por voltaje (`S` / `SW_CTRL`), temporizador `NE555` y reguladores lineales `LM317` y `7805`.

### Interfaz móvil y mejoras generales
- Todas las funciones (Escáner offline y Tutores MOSFET/BJT) disponibles para todos los usuarios.
- Ventanas del Escáner, Tutores y **Acerca de JhOhm** adaptadas al área segura de Android y pantallas angostas, con enlace clicable directo al repositorio en GitHub.

## [v1.3.1] - 2026-12-22

### Anotaciones, Modo Calco e Informe de Laboratorio (100 % offline)
- **Anotaciones de texto libre (`📝 Texto` / tecla `T`):** agrega notas multilínea directamente sobre el esquemático con paleta de símbolos técnicos (`Ω`, `µ`, `π`, `≈`, `±`, `Δ`, `ω`, `φ`, `θ`, `√`, `²`, `∠`, `→`, `≤`, `≥`), tamaño ajustable, 7 colores adaptativos, negrita y marco opcional. Persisten en `.json`, soportan Undo/Redo, selección múltiple, copiar/pegar y exportación fiel a PNG.
- **Modo Calco rápido 100 % offline (`🖼 Calco` / `📁 Archivo ▼ → Imagen de calco`):** carga una imagen PNG/JPG/BMP detrás de la rejilla en PC y Android (SAF) para calcar esquemáticos de guías o fotos de papel, con controles en vivo de visibilidad, opacidad, escala, rotación 90°, inversión de colores y movimiento (sin aparecer en los PNG ni en los informes exportados).
- **Informe de laboratorio HTML / PDF (`⚙ Opciones ▼ → 📄 Informe de laboratorio (HTML / PDF)...`):** genera un documento `.html` autónomo 100 % offline listo para imprimir o guardar como PDF desde cualquier navegador, incluyendo encabezado personalizable, esquema en Fondo Blanco, lista de materiales (BOM), tabla de punto de operación `.op`, gráficas activas con métricas automáticas, observaciones y apéndice SPICE.

## [v1.3.0] - 2026-12-22

### Nuevos dispositivos y editor de fuentes
- **Diodos Zener (`BV`/`IBV`):** soporte completo de ruptura inversa en `.op`, `.dc`, `.tran` y `.ac`, estado `"Ruptura Zener"` en diagnóstico DC, símbolo Zener en lienzo y PNG, presets reales (`1N4728A` 3.3V, `1N4733A` 5.1V, `1N4742A` 12V) y nuevo ejemplo integrado **`Regulador Zener 5.1V`**.
- **Fuentes de corriente `SIN`/`PULSE` y editor interactivo de fuentes:** soporte de ondas senoidales, pulsos (3 y 7 parámetros SPICE) y excitación AC (Bode) en fuentes de corriente y voltaje, con editor estructurado en la barra de propiedades y ventana modal `⚙ Configurar...` (accesible con doble clic).
- **Fuentes dependientes (`VCVS`, `VCCS`, `CCCS`) y presets reales ampliados:** acceso directo desde **`⚡ Fuentes ▼`** y lista desplegable de modelos reales (Schottky, LED, Zener, `2N7000`, `BS170`, `IRF540`, `BS250`, `IRF9540`, `2N3904`, `BC547`, `TIP31C`, `2N3906`, `BC557`, `TIP32C`).

### Laboratorio de caracterización (`🧪 Lab ▼`) y librerías portátiles
- **Nuevos caracterizadores `🔌 BJT Lab` y `⚡ Diodo / Zener Lab`:** interfaz de 2 paneles con tablas editables en casillas (pegado directo desde Excel/CSV, `➕ Fila`, `◀▶ Invertir cols` y columnas calculadas en vivo), extracción de `BF`/`IS`/`VAF` (NPN/PNP) e `IS`/`N`/`BV`/`IBV`, gráficas Exp vs Sim con `⟲ Reajustar`, validación `.csv` y librerías persistentes (`libreria_bjt.json`, `libreria_diodos.json`).
- **Empaquetar selección en Bloque IC (`📦 Empaquetar IC`):** selecciona un grupo de componentes en el lienzo para generar automáticamente un bloque `.subckt` con sus pines de frontera, editar su nombre/código, guardarlo en `📚 Librería IC` y reemplazar la selección en el esquema conservando las conexiones eléctricas (reversible con Deshacer).
- **Exportar / Importar respaldo de librerías (`.json`, PC ↔ Android):** comparte todos tus bloques IC, MOSFETs, BJTs y Diodos personalizados en un único archivo `jhohm_librerias_backup.json` desde `⚙ Opciones ▼`, `📚 Librería IC ▼` o `🧪 Lab ▼`.

### Productividad del editor y Android moderno (Android 16 / 16 KB / SAF)
- **Selección múltiple, copiar/pegar/duplicar y sondas interactivas (`📍 Sonda`):** selección por caja (`▭ Caja`, `Shift+arrastrar`, `Ctrl+A`), `Ctrl+C`/`Ctrl+V`/`Ctrl+D`, sondas directas sobre cables y componentes, biblioteca de **9 circuitos de ejemplo**, indicador de cambios sin guardar (`*`), autoguardado con recuperación de sesión, `💾 Guardar` directo + `📝 Guardar como...` y `🕒 Circuitos recientes`.
- **Interfaz responsiva para celular y tablet/PC:** pestañas dedicadas en celular (`📐 Esquema` / `📊 Resultados`), zoom amplio `0.20×–3.0×`, botón `🔍 Encajar`, modo `🔲 Expandir` y detección nativa de barras de sistema en Android (`WindowInsets`).
- **Android listo para Google Play:** paquete `com.jhobar.jhohm`, `targetSdk 36` (Android 16), alineación de páginas nativa de **16 KB**, y migración completa al selector nativo de Android (**SAF**) sin permisos invasivos de almacenamiento.

## [v1.2.0] - 2026-12-19

### Editor esquemático
- **Espejo horizontal de componentes (`⇄ Espejo`, teclas `H` o `X`):** permite voltear horizontalmente cualquier componente en espejo (MOSFET, BJT, OpAmp, diodos, subcircuitos IC, etc.) desde cualquier rotación previa, conservando conexiones exactas en la netlist SPICE, vista previa, exportación PNG y soporte completo de Deshacer/Rehacer.
- **Movimiento y rotación de etiquetas:** ahora se pueden arrastrar suavemente y rotar (Horizontal ↔ Vertical con tecla `R` o botón `🔄 Rotar`) las etiquetas generadas de nodo/voltaje DC (`⚡ V`), las etiquetas de corriente DC (`⚡ I`) y las etiquetas de usuario (`Vout`, `Vin`, `Vcc`, etc., moviendo su recuadro con línea guía automática sin desconectar el pin eléctrico o volteándolas con `H`/`X`). Los ajustes se guardan en el `.json` y se reflejan fielmente en el PNG.

### Exportación PNG de esquemáticos y gráficas
- **Encuadre automático sin recorte en `PNG Esquema`:** calcula el área exacta de todos los componentes, cables, textos largos y etiquetas DC, ampliando dinámicamente la resolución (hasta `2800 × 2000`) o ajustando la escala para que circuitos grandes siempre se exporten completos y sin solapamientos.
- **Tipografía TrueType suavizada y selector `🔤 Fuente PNG` en `⚙ Opciones ▼`:** reemplaza la fuente bitmap por defecto por renderizado suavizado con antialiasing, con 5 estilos seleccionables para esquemas y gráficas: **Moderna (Sans)**, **Técnica (Monospace)**, **Académica (Serif)**, **Negrita (Sans Bold)** y **Clásica (Pixel 5×7)**.
- **Gráficas PNG de alta calidad (`1600 × 900`) y título editable:** curvas suavizadas con antialiasing sub-píxel y máscara de cobertura sin cortes en vértices, ejes con intervalos redondos limpios (incluyendo línea de referencia en `0` y décadas + sub-rejilla logarítmica en Bode), y campo **`Título PNG`** en la barra de cada gráfica para personalizar el encabezado superior de la imagen exportada.

## [v1.1.1] - 2026-12-18

### Mejoras en el Caracterizador de MOSFET
- **Aviso automático de inconsistencia entre tablas:** alerta cuando el parámetro `KP` obtenido de la curva de salida ($I_D\text{–}V_{DS}$) difiere en más de un 35% respecto al de la curva de transferencia ($I_D\text{–}V_{GS}$), ayudando a detectar desfases en `VGS fijo`, caída en resistencia de fuente o deriva térmica.
- **Nuevo modo `⚖ Óptimo (Ambas curvas)`:** además del modo analítico clásico y `🎯 Óptimo (Salida)`, ahora permite optimizar `VTO`, `KP` y `LAMBDA` buscando el mejor compromiso entre transferencia y salida simultáneamente.
- **Validación enfocada en $I_D\text{–}V_{DS}$:** se simplificó la pestaña **`📋 Validación`** para centrarse en la tabla experimental vs simulado de salida (exportable a `.csv`), manteniendo la comparación gráfica `ID vs VGS (Exp vs Sim)`.

## [v1.1.0] - 2026-12-18

### Nuevas funciones
- **Caracterizador de MOSFET desde curvas de laboratorio (`🧪 MOSFET Lab`):**
  - Permite ingresar o pegar tablas experimentales desde Excel/Sheets/CSV/Word para **NMOS y PMOS** ($I_D$ vs $V_{GS}/V_{SG}$ e $I_D$ vs $V_{DS}/V_{SD}$, con soporte para comas decimales, sufijos de ingeniería y tablas de 2 o 3 columnas con `V1`).
  - Extrae automáticamente **`VTO` ($V_{th}$)**, **`KP`** y **`LAMBDA` ($\lambda$)** mediante el **método analítico de laboratorio** (regresión lineal de $\sqrt{I_D}$ vs $V_{GS}$ y detección automática de saturación en $I_D$ vs $V_{DS}$) o el **ajuste óptimo global** sobre la curva completa (región tríodo + saturación).
  - Gráficas interactivas comparando datos experimentales vs modelo simulado ($\sqrt{I_D}$ vs $V_{GS}$, $I_D$ vs $V_{GS}$ e $I_D$ vs $V_{DS}$) y **tablas de validación Exp vs Sim** tanto para **transferencia** como para **salida**, exportables a **`.csv`**.
- **Librería persistente de MOSFETs caracterizados (`⭐ Mis MOSFETs`):**
  - Guarda los MOSFETs caracterizados en disco (Linux, Windows y Android) para colocarlos directamente en el editor esquemático, aplicarlos a un transistor existente o copiar/insertar su directiva `.model` en el Netlist SPICE.

### Mejoras de interfaz
- **Botón `⟲ Reajustar` en todas las gráficas del simulador** (Transitorio, Barrido DC, Bode AC, FFT, ventanas flotantes y Caracterizador MOSFET) y bloqueo del desplazamiento accidental al usar la rueda del ratón sobre las gráficas.

## [v1.0.0] - 2026-12-17

### Lanzamiento inicial multiplataforma
- **Editor esquemático visual** con zoom/pan, deshacer/rehacer, etiquetas de nodo, guardado en JSON y exportación a **PNG** (incluyendo modo **Fondo Blanco**).
- **Motor SPICE MNA disperso** con soporte para `R`, `C`, `L`, diodos, **MOSFET de 4 terminales** (NMOS/PMOS con `GAMMA`/`PHI`, `LAMBDA` y parásitas), **BJT** (NPN/PNP), OpAmp ideal, `LM741`, fuentes independientes (`DC`, `SIN`, `PULSE`) y controladas (`VCVS`, `VCCS`, `CCCS`).
- **Análisis de simulación:** `.op`, `.dc` (simple y doble), `.tran`, `.ac` (Bode), espectro **FFT** y barridos paramétricos `.step`, con menú desplegable interactivo de directivas.
- **Diagnóstico DC en vivo:** etiquetas de voltaje (`⚡ V`) y corriente (`⚡ I`) sobre el esquemático y parámetros de pequeña señal ($g_m$, $g_{mb}$, $r_o$, $V_{DS,\text{sat}}$ y región de operación).
- **Curvas características rápidas** para MOSFET ($I_D\text{–}V_{DS}$, $I_D\text{–}V_{GS}$) y BJT ($I_C\text{–}V_{CE}$, $I_C\text{–}V_{BE}$).
- **Subcircuitos `.subckt` parametrizados (`PARAMS:`)** editables por instancia y **📚 Librería IC** con 8 plantillas analógicas/CMOS (`DIV_2X`, `PUENTE_RECT`, `ESPEJO_NMOS`, `PAR_DIF_NMOS`, `INV_CMOS`, `ESPEJO_CASCODE`, `PAR_DIF_ACTIVO`, `AMP_2ETAPAS`).
- **Visor de gráficas** con cursores `X1`/`X2`, evaluador matemático, métricas automáticas de Bode y transitorio, tabla de muestras y exportación a **PNG** y **CSV**.
- **Empaquetado multiplataforma** con nuevo ícono oficial de JhOhm para **Linux (AppImage)**, **Windows (`.exe`)** y **Android (`.apk`)**.
