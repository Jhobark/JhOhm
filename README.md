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

- **Editor esquemático visual:** lienzo con zoom amplio (`0.20×–3.0×`), encaje automático (`🔍 Encajar`), modo pantalla completa (`🔲 Expandir`), rotación, **espejo horizontal (`◀▶ Espejo`)**, deshacer/rehacer, etiquetas de nodo, voltaje (`⚡ V`) y corriente (`⚡ I`) **movibles y rotables**, guardado en formato JSON y exportación a **PNG sin recorte** con tipografía suavizada seleccionable y modo **Fondo Blanco** listo para informes.
- **Interfaz responsiva para celular, tablet y PC:** navegación enfocada por pestañas (`📐 Esquema` / `📊 Resultados`) en pantallas móviles, paneles integrados de exportación y configuración SPICE compatibles con teclado táctil, tablas desplazables horizontalmente y **adaptación automática a botones de navegación y barras del sistema en Android** (con selector manual en opciones).
- **Motor SPICE de alto rendimiento:** resolución nodal modificada (MNA) dispersa en Rust con soporte para:
  - Componentes pasivos (`R`, `C`, `L`) y fuentes independientes (`DC`, `SIN`, `PULSE`).
  - Semiconductores: diodos, **MOSFET de 4 terminales** (NMOS/PMOS con efecto cuerpo, `LAMBDA` y capacitancias parásitas), **BJT** (NPN/PNP modelo Ebers-Moll) y OpAmp ideal / macromodelo `LM741`.
  - Fuentes controladas (`VCVS`, `VCCS`, `CCCS`).
- **Análisis completos:**
  - **`.op` (Punto de operación DC):** etiquetas de voltaje (`⚡ V`) y corriente (`⚡ I`) directamente sobre el esquemático, más diagnóstico en vivo de pequeña señal ($g_m$, $g_{mb}$, $r_o$, $V_{DS,\text{sat}}$ y región de operación: corte, tríodo, saturación).
  - **`.dc` (Barrido DC simple y doble):** incluye generador rápido de curvas características de MOSFET ($I_D\text{–}V_{DS}$, $I_D\text{–}V_{GS}$) y BJT ($I_C\text{–}V_{CE}$, $I_C\text{–}V_{BE}$).
  - **`.tran` (Análisis transitorio)** con métricas automáticas ($t_r$, $t_f$, *slew rate* SR+/SR-, sobreimpulso) y **espectro FFT**.
  - **`.ac` (Barrido AC / Bode)** linealizado alrededor del punto de operación con métricas automáticas de ganancia, ancho de banda y márgenes.
  - **`.step`** para barridos paramétricos.
- **Subcircuitos y Librería IC (`📚 Librería IC`):** soporte de `.subckt` parametrizados (`PARAMS:`) editables por instancia, con bloques listos para usar (`DIV_2X`, `PUENTE_RECT`, `ESPEJO_NMOS`, `PAR_DIF_NMOS`, `INV_CMOS`, `ESPEJO_CASCODE`, `PAR_DIF_ACTIVO`, `AMP_2ETAPAS` y `LM741`).
- **Caracterizador de MOSFET de laboratorio (`🧪 MOSFET Lab`):** importa tablas experimentales ($I_D\text{–}V_{GS}/V_{SG}$ e $I_D\text{–}V_{DS}/V_{SD}$ desde Excel/CSV), calcula automáticamente `VTO`, `KP` y `LAMBDA` (método analítico y ajuste óptimo), valida el margen de error en transferencia y salida con exportación a **CSV**, y guarda los transistores caracterizados en tu librería persistente para reutilizarlos en cualquier circuito.
- **Visor de gráficas avanzado:** cursores `X1`/`X2`, botón **`⟲ Reajustar`**, evaluador de expresiones matemáticas, tabla de muestras, ventana flotante, modo **Fondo Blanco**, título personalizado para imágenes y exportación a **PNG suavizado de alta calidad** (con tipografía seleccionable) y **CSV**.

---

## Reportar errores y sugerencias

¿Encontraste un fallo o tienes una idea para una próxima versión? Puedes abrir un reporte en la pestaña **[Issues](https://github.com/Jhobark/JhOhm/issues)**.

---

## Licencia

**JhOhm** es software de código cerrado. Todos los derechos reservados. Consulta el archivo [LICENSE](LICENSE) para más detalles sobre los términos de uso.
