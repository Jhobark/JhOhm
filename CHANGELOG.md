# Historial de cambios (Changelog)

Todas las versiones notables de **JhOhm** se documentan en este archivo.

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
