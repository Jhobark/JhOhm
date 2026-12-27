<p align="center">
  <img src="assets/jhohm_icon_256.png" alt="Logo de JhOhm" width="140" />
</p>

<h1 align="center">JhOhm</h1>

<p align="center">
  <strong>Editor esquemático y simulador de circuitos tipo SPICE multiplataforma</strong><br/>
  Linux · Windows · Android
</p>

<p align="center">
  <a href="https://github.com/Jhobark/JhOhm/releases/latest">
    <img src="https://img.shields.io/github/v/release/Jhobark/JhOhm?label=Descargar&color=2ea043&style=for-the-badge" alt="Última versión" />
  </a>
</p>

---

## Descargar última versión

Los ejecutables oficiales se publican en la sección de **[Releases](https://github.com/Jhobark/JhOhm/releases/latest)**.

| Plataforma | Archivo | Requisitos |
| :--- | :--- | :--- |
| **Linux (64-bit)** | `JhOhm-x86_64.AppImage` | Distribución Linux x86_64 (FUSE) |
| **Windows (64-bit)** | `JhOhm.exe` | Windows 10 / 11 (64-bit) |
| **Android** | `JhOhm.apk` | Android 7.0+ (ARM64 / `arm64-v8a`) |

### Cómo ejecutar

- **Linux:**
  ```bash
  chmod +x JhOhm-x86_64.AppImage
  ./JhOhm-x86_64.AppImage
  ```
- **Windows:** ejecuta directamente `JhOhm.exe` (no requiere instalación).
- **Android:** descarga `JhOhm.apk` e instálalo (puede requerir habilitar *"Instalar aplicaciones desconocidas"*).

---

## Características principales

- **📷 Escáner de Esquemáticos 100 % Offline (IA en el dispositivo):** convierte fotos o capturas de esquemáticos en circuitos simulables sin conexión a internet (modelos FP16 embebidos), con detección de componentes, terminales y lectura OCR de valores, recorte, rotación 90°, vista de redes/uniones, edición de símbolos y **unión interactiva de 2 pines (`🔗 Unir 2 pines`)**.
- **🎓 Tutores interactivos de amplificadores (MOSFET y BJT):**
  - **Tutor MOSFET:** resolución paso a paso (Thévenin, punto Q, verificación de región de saturación/tríodo/corte, modelo híbrido-π, ganancia, impedancias y polos/Bode), ejercicios guiados, modo Quiz, exportación Markdown y **Diseñador / Síntesis de Amplificadores (`🛠 Diseñar`)** con valores comerciales E24/E12 y verificación real SPICE.
  - **Tutor BJT:** análisis paso a paso para 9 topologías (activa, saturación y corte), modelo híbrido-π, efecto Miller, ejercicios guiados y modo Quiz.
- **Editor esquemático visual (PC, tablet y celular):** lienzo responsivo con zoom/pan, **`🔍 Encajar`**, modo **`🔲 Expandir`**, selección múltiple (`▭ Caja`, `Shift+clic`, `Ctrl+A`), copiar/pegar/duplicar, rotación, **espejo horizontal (`⇄ Espejo`)**, **anotaciones de texto libre (`📝 Texto`)** con símbolos técnicos, **modo calco rápido (`🖼 Calco`)** para trazar sobre imágenes/fotos de referencia, deshacer/rehacer, herramienta interactiva **`📍 Sonda`** (tocar nodo/componente para graficar), indicador de cambios sin guardar (`*`), autoguardado/recuperación de sesión, `🕒 Circuitos recientes`, etiquetas movibles/rotables (`⚡ V`, `⚡ I`) y exportación a **PNG sin recorte** con tipografía suavizada y modo **Fondo Blanco**.
- **Informes de laboratorio (HTML / PDF 100 % offline):** genera con un clic un informe completo listo para imprimir o guardar como PDF con esquemático en Fondo Blanco, BOM, tabla `.op`, gráficas con métricas automáticas, desarrollo opcional del Tutor MOSFET/BJT (con diagrama híbrido-π), observaciones y apéndice SPICE.
- **Biblioteca de circuitos de ejemplo (`📚 Circuitos de ejemplo`):** 9 circuitos listos para simular (Filtro RC, RLC Subamortiguado, Rectificador Puente, Amplificador Emisor Común BJT, Amplificador Fuente Común NMOS, Inversor CMOS VTC, OpAmp Inversor, Espejo de Corriente NMOS y **Regulador Zener 5.1V**).
- **Motor SPICE de alto rendimiento:** resolución nodal modificada (MNA) dispersa en Rust con soporte para:
  - Componentes pasivos (`R`, `C`, `L`), **acoplamiento magnético / transformadores (`K`)**, **interruptor controlado por voltaje (`S`)** y fuentes independientes de **voltaje y corriente** (`DC`, `SIN`, `PULSE`, `+ AC` para Bode) con **editor interactivo** de parámetros.
  - Semiconductores con presets reales: **diodos y diodos Zener** (`BV`/`IBV`, Schottky, LED), **MOSFET de 4 terminales** (NMOS/PMOS con efecto cuerpo, `LAMBDA` y capacitancias parásitas), **BJT** (NPN/PNP modelo Ebers-Moll) y OpAmp ideal / macromodelo `LM741`.
  - Fuentes controladas (`VCVS`, `VCCS`, `CCCS`) nativas en el editor esquemático.
- **Análisis completos:**
  - **`.op` (Punto de operación DC):** etiquetas de voltaje (`⚡ V`) y corriente (`⚡ I`) directamente sobre el esquemático, más diagnóstico en vivo de pequeña señal ($g_m$, $g_{mb}$, $r_o$, $V_{DS,\text{sat}}$ y región de operación: corte, tríodo, saturación, ruptura Zener).
  - **`.dc` (Barrido DC simple y doble):** incluye generador rápido de curvas características de MOSFET ($I_D\text{–}V_{DS}$, $I_D\text{–}V_{GS}$) y BJT ($I_C\text{–}V_{CE}$, $I_C\text{–}V_{BE}$).
  - **`.tran` (Análisis transitorio)** con métricas automáticas ($t_r$, $t_f$, *slew rate* SR+/SR-, sobreimpulso) y **espectro FFT**.
  - **`.ac` (Barrido AC / Bode)** linealizado alrededor del punto de operación con métricas automáticas de ganancia, ancho de banda y márgenes.
  - **`.noise` (Análisis de ruido espectral):** densidad espectral de ruido de salida/entrada, ruido RMS integrado y desglose por componente.
  - **`.temp` y `.step`** para simulación térmica y barridos paramétricos / de temperatura.
- **Subcircuitos jerárquicos y Librería IC (`📚 Librería IC`):** soporte de `.subckt` parametrizados (`PARAMS:`) editables por instancia, bloques listos para usar (`DIV_2X`, `PUENTE_RECT`, `ESPEJO_NMOS`, `PAR_DIF_NMOS`, `INV_CMOS`, `ESPEJO_CASCODE`, `PAR_DIF_ACTIVO`, `AMP_2ETAPAS`, `LM741`, `NE555`, `LM317`, `7805`, `TRAFO` y `SW_CTRL`) y botón **`📦 Empaquetar IC`** para convertir cualquier grupo de componentes seleccionados en un bloque `.subckt` reutilizable con detección automática de pines.
- **Laboratorio de caracterización experimental (`🧪 Lab ▼`):**
  - **`🧪 MOSFET Lab`:** tablas en casillas editables ($I_D\text{–}V_{GS}/V_{SG}$ e $I_D\text{–}V_{DS}/V_{SD}$, pegado desde Excel/CSV), extracción de `VTO`, `KP` y `LAMBDA` (analítico y óptimo), gráficas Exp vs Sim y exportación `.csv`.
  - **`🔌 BJT Lab`:** caracterizador NPN/PNP en tablas editables para extraer $\beta_F$, $I_S$ y voltaje Early $V_{AF}$.
  - **`⚡ Diodo / Zener Lab`:** extracción de $I_S$, $N$ (Shockley) y ruptura inversa Zener ($B_V$, $I_{BV}$).
  - **Respaldo portátil de librerías (`.json`, PC ↔ Android):** exporta e importa en un solo archivo todos tus bloques IC, MOSFETs, BJTs y Diodos personalizados entre tu PC y tu teléfono.
- **Visor de gráficas avanzado:** cursores `X1`/`X2`, botón **`⟲ Reajustar`**, evaluador de expresiones matemáticas, tabla de muestras, ventana flotante, modo **Fondo Blanco**, título personalizado para imágenes y exportación a **PNG suavizado de alta calidad** (con tipografía seleccionable) y **CSV**.

---

## Privacidad

JhOhm funciona **100 % sin conexión**, no recopila datos personales ni telemetría y utiliza el selector nativo de archivos de Android (SAF) sin permisos invasivos de almacenamiento. Consulta nuestra **[Política de Privacidad](PRIVACY_POLICY.md)** (versión web: [privacy.html](https://jhobark.github.io/JhOhm/privacy.html)).

---

## Reportar errores y sugerencias

¿Encontraste un fallo o tienes una idea para una próxima versión? Puedes abrir un reporte en la pestaña **[Issues](https://github.com/Jhobark/JhOhm/issues)**.

---

## Licencia

**JhOhm** es software de código cerrado. Todos los derechos reservados. Consulta el archivo [LICENSE](LICENSE) para más detalles sobre los términos de uso.
