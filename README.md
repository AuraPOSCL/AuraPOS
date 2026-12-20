<div align="center">

# ⚡ AuraPOS v1.0 Enterprise

**El Sistema de Punto de Venta (POS) y ERP Offline-First definitivo para el retail tradicional, minimarkets y botillerías en Chile.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![UI](https://img.shields.io/badge/UI-PySide6%20%2F%20Qt6%20Obsidian%20Glass-41CD52?style=flat-square&logo=qt&logoColor=white)
![Win7](https://img.shields.io/badge/Legacy-Windows%207%20PySide2-0078D6?style=flat-square&logo=windows&logoColor=white)
![Compiler](https://img.shields.io/badge/Build-Nuitka%20C%2B%2B%20Nativo-orange?style=flat-square)
![Database](https://img.shields.io/badge/Database-SQLite%20WAL%20%2B%20FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Cloud](https://img.shields.io/badge/Cloud-Supabase%20Storage%20%26%20Edge-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%207%2F10%2F11-0078D6?style=flat-square&logo=windows&logoColor=white)
![Support](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/AuraPOSCL/AuraPOS/main/feedback/stats.json&style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square)

[⭐ Ver Reseñas Verificadas y Marcador de Efectividad](./feedback/RESENAS.md)

</div>

---

## 🎯 ¿Qué es AuraPOS Enterprise?

**AuraPOS Enterprise** es un software de Punto de Venta (POS) y gestión ERP diseñado específicamente para la realidad operativa, tributaria y comercial del comercio minorista chileno (almacenes de barrio, minimarkets, botillerías, panaderías, ferreterías y distribuidoras).

A diferencia de los sistemas web tradicionales que se congelan cuando falla internet o cobran comisiones por cada terminal lento, AuraPOS opera bajo una arquitectura **100% Offline-First** compilada a código nativo (**Nuitka C++** en Windows 10/11 y **PySide2** para equipos antiguos con Windows 7 SP1), garantizando **latencia de milisegundos al escanear** incluso con más de **120.000 ventas históricas y 6.500+ productos**.

---

## 🏗️ Arquitectura Técnica y Rendimiento

| Componente | Tecnología Implementada | Beneficio Operativo Real |
| :--- | :--- | :--- |
| **Interfaz Gráfica** | **PySide6 (Qt6) Obsidian Liquid Glass** + compatibilidad **PySide2 (Qt5)** | 60 FPS fluidos, soporte HiDPI / escala configurable (100%–150%), scroll táctil/touchpad nativo. |
| **Modo Rendimiento** | Detección automática de hardware (`RAM <= 2.3 GB` o `<= 2 núcleos`) | Apaga sombras DWM y animaciones en PCs antiguos para mantener fluidez total. |
| **Motor de Datos** | **SQLite en modo WAL** (`busy_timeout=10000`, transacciones `BEGIN IMMEDIATE`) | Cero bloqueos entre caja, respaldos y estadísticas; resistente a cortes de luz. |
| **Buscador Instantáneo** | **SQLite FTS5** (Full-Text Search) con triggers en tiempo real | Búsqueda por nombre, código de barras o jergas/modismos locales en <5 ms. |
| **Impresión Térmica** | **ESC/POS RAW Spooler Nativo (Windows)** | Compatible con 58mm (32 col.) y 80mm (42 col.), corte de papel, logo monocromático y gaveta RJ11. |
| **Nube y Backups** | **Supabase + Puente GitHub (Edge Functions)** | Sincronización de ventas en segundo plano y respaldos `.zip` (BD + CAF) programables por el dueño. |
| **Seguridad Local** | **PBKDF2-HMAC-SHA256** (250.000 iteraciones) + bloqueo anti fuerza bruta | Protección de contraseñas, PINs de 4 dígitos, HWID único y auditoría forense SHA-256. |

---

## 🧩 Detalle Completo de Módulos (Comparativa 1 a 1)

### 1. 🛒 Mesón de Ventas (POS) de Alta Velocidad
* **Multiticket Estilo Chrome (`F2`):** Hasta 6 carritos en paralelo sin perder descuentos, socios ni ítems.
* **Atajos completos de teclado:**
  * `F1` Buscador instantáneo | `F2` Nuevo Ticket | `F3` Ítem Libre / Venta Rápida | `F4` Multiplicador Cantidad
  * `F5` Verificador de Precios en vivo | `F6` Cambio Rápido de Producto | `F7` Radar "No Hay / Lo Pidieron"
  * `F11` Pantalla Completa | `F12` Cobrar | `Esc` Limpiar / Cancelar
* **Balanza y Pesables:** Decodificador automático de etiquetas **EAN-13 (Prefijo 20)** y modal dual para vender al peso por **Monto exacto ($)** o **Kilogramos (Kg)**.
* **Precios Mayoristas Automáticos:** Escala de precio mayorista automática al alcanzar la cantidad umbral configurada por producto.
* **Favoritos y Categorías:** Grilla visual táctil que redirige automáticamente a cantidad (Enter vacío = 1) para evitar errores de cobro.
* **Impresión Desacoplada:** Hilo asíncrono independiente para tickets y apertura de gaveta RJ11; si se acaba el papel o falla la impresora, **la venta jamás se pierde ni se detiene**. Incluye botón de **Reimpresión de Última Boleta (`🖨️`)**.
* **Cumplimiento Legal Chile:**
  * **Ley N° 20.956 (Ley de Redondeo)** aplicada estrictamente solo en pagos en efectivo (y en la porción efectivo de pagos mixtos).
  * Desglose exacto de **Valor Neto, IVA (19%) e ILA (D.L. 825)** en cada venta.
* **Fidelización por RUT:** Validación Módulo 11 de RUT chileno, acumulación y canje de **Puntos** configurables por cada $1.000 CLP.
* **Medios de Pago:** Efectivo (con cálculo de vuelto y billetes rápidos), Débito, Crédito, Transferencia Bancaria Directa (con datos SBIF), Pago Mixto y Fiado Flexible.

### 2. 📦 Gestión de Bodega e Inventario
* **Catálogo Paginado a 60 FPS:** Semáforo visual de stock crítico/bajo mínimo, costos netos, márgenes en vivo y jergas/modismos de búsqueda (`aliases`).
* **Importadores Masivos:** Carga desde **Excel (`.xlsx`)** y lectura directa de **Facturas Electrónicas XML del SII** con detección de SKUs nuevos.
* **Flejes de Góndola 80mm:** Impresión térmica directa de flejes de precio gigante con código de barras **CODE128** y escala mayorista.
* **Fecha de Vencimiento y Módulo Anti-Merma:** Campo `YYYY-MM-DD` validado; alerta productos próximos a vencer y sugiere **Packs de Rescate** con un clic.
* **Inteligencia de Panadería:** Alerta de pan del día anterior pendiente de merma y sugerencia de remate cuando baja el flujo antes del cierre.
* **Herramientas de Precio:** Calculadora por margen neto con redondeo psicológico `.990` y ajuste masivo de precios por porcentaje y categoría.

### 3. 📓 Libreta Inteligente de Fiados (Dinero y Envases)
* **Vecinos Frecuentes y Fiado Express:** Con tope configurable por vendedor y opción de exigir PIN de Administrador.
* **Score Crediticio Automático (0 a 100):** Calcula confiabilidad del cliente según compras al contado, abonos, antigüedad y días de mora.
* **Control de Envases Retornables:** Registro de botellas prestadas/devueltas por vecino y balance de envases en patio.
* **Abonos flexibles y Cobranza WhatsApp:** Envío de recordatorio de deuda en 1 clic por WhatsApp y política configurable de abono mínimo.

### 4. 🔒 Control de Turnos, Seguridad Antirrobo y Capacitación
* **Apertura Obligatoria de Caja:** Al iniciar el sistema y tras cada cierre de turno (solo un Administrador o PIN Admin puede omitir).
* **Arqueo y Ticket Z:** Calculadora rápida de billetes y monedas chilenas, modalidad **Arqueo Normal** o **Arqueo Ciego**, historial de cierres Z y tope de seguridad en gaveta.
* **Motor Antirrobo Silencioso (`void_logs` + `audit_logs`):** Registra en segundo plano (0 ms) cada ítem quitado, cantidad disminuida, ticket cancelado y uso de Venta Libre (`F3`), generando alertas silenciosas al dueño si se superan umbrales por turno.
* **Modo Entrenamiento (Sandbox):** Clona la BD a un entorno aislado para capacitar cajeros nuevos sin afectar stock ni contabilidad real.
* **Pausa Rápida (`🔒`):** Bloqueo instantáneo con teclado numérico y PIN de 4 dígitos.

---

## 💼 Modelo Comercial: Planes vs Add-ons Modulares

> **Importante:** En AuraPOS los **Planes** definen la estructura operativa (cajas, sucursales y nivel de ERP), mientras que los **Add-ons** son módulos especializados independientes que cualquier cliente puede activar (con prueba gratuita de 7 días). Todas las tarifas están expresadas en **UF + IVA (19%)** vigente en Chile *(con referencia aproximada calculada al valor de la UF del mes)*.

### 📊 Comparativa Oficial de Planes

| Característica / Módulo | 🟢 AuraPOS Básico<br>**0,60 UF + IVA / mes** | 🔵 AuraPOS Pro ERP<br>**1,25 UF + IVA / mes** | 🟣 AuraPOS Enterprise<br>**2,20 UF + IVA / mes** |
| :--- | :---: | :---: | :---: |
| **Prueba Gratuita Inicial** | 15 días corridos | Escalable tras prueba | Escalable tras prueba |
| **Cajas Incluidas** | **1 Caja** | **Hasta 3 Cajas**<br>*(+0,25 UF + IVA/mes c/u desde la 4ª)* | **Hasta 3 Cajas por sucursal (máx. 6 totales)**<br>*(+0,20 UF + IVA/mes c/u extra)* |
| **Sucursales Incluidas** | **1 Sucursal** | **1 Sucursal** | **Hasta 2 Sucursales**<br>*(+0,60 UF + IVA/mes c/u extra, incluye 2 cajas)* |
| **Mesón POS, Multiticket, Bodega, Conteo Pistola y Arqueo Z** | ✅ Incluido | ✅ Incluido | ✅ Incluido |
| **Boleta Electrónica SII (DTE 39)** | 🚀 *Incluida (Activa Día 1 de lanzamiento)* | 🚀 *Incluida (Activa Día 1 de lanzamiento)* | 🚀 *Incluida (Activa Día 1 de lanzamiento)* |
| **Contabilidad Base:** Libro Diario, Libro Mayor (Partida Doble) y Asientos Manuales | ✅ Incluido | ✅ Incluido | ✅ Incluido |
| **ERP Operativo:** Flujo de Caja, Compras, Cuentas por Pagar, Gastos, F29, Calendario `.ics`, Radar F7 y Excel BI | ✅ Incluido | ✅ Incluido | ✅ Incluido |
| **Estado de Resultados Real (P&L)** + **Matriz ABC Pareto 80/20** | ❌ | ✅ Incluido | ✅ Incluido |
| **Clientes VIP / Comerciantes** (descuento automático por RUT) | ❌ | ✅ Incluido | ✅ Incluido |
| **Simulador de Inversión por Caja / Bulto (.990 y Punto de Equilibrio)** | ❌ | ✅ Incluido | ✅ Incluido |
| **Cotizaciones Multi-Proveedor y Órdenes de Compra** (recepción directa a Bodega y F29) | ❌ | ✅ Incluido | ✅ Incluido |
| **RRHH y Liquidaciones:** Contratos, comisiones y descuento automático de consumo interno/faltantes | ❌ | ✅ Incluido | ✅ Incluido |
| **Roles Personalizados (RBAC) y Bóveda Forense SHA-256 + Detector de Anomalías (Z-Score)** | ❌ | ✅ Incluido | ✅ Incluido |
| **Multi-Sucursal:** Stock independiente por bodega, Guías de Traslado y Consolidado Gerencial | ❌ | ❌ | ✅ Incluido |
| **BI Predictivo:** Predicción de Demanda 7 Días (estacionalidad) y Combos Automáticos Market Basket | ❌ | ❌ | ✅ Incluido |

### 🎁 Beneficios y Reglas Comerciales de Suscripción
* **⚖️ Cláusula de Uso Justo:** Si tu negocio crece por sobre las cajas o sucursales incluidas en Pro o Enterprise, el sistema **no corta tu operación**: habilita el crecimiento modular (`+0,25` / `+0,60` / `+0,20 UF + IVA`) según la tabla oficial.
* **🤝 Programa de Referidos ("Invita a un Colega"):** Comparte tu **Código de Referido** desde Ajustes o Aura Store y obtén **50% de descuento** en 1 mensualidad por cada comercio referido que complete su prueba y pague su primer mes completo *(acumulable en mensualidades sucesivas, no canjeable por efectivo)*.
* **🏖️ Beneficio Anual de Pausa (Máximo 1 Mes por Año Calendario — Modalidades Excluyentes):** Con antigüedad mínima de **2 meses pagados efectivos** y pagos al día, puedes solicitar 1 vez al año *(eligiendo una sola modalidad)*:
  * **Modalidad A — "Mes de Respiro":** Exoneración del 100% del mes ante fuerza mayor acreditada (licencia médica, parte policial o siniestro) o ventas netas mensuales iguales a `$0` o inferiores al 20% del promedio de los últimos 3 meses activos (acreditado con F29 / Registro SII).
  * **Modalidad B — "Vacaciones sin Cobro":** Congelamiento acumulable hasta 30 días en el año calendario (ej. 15 días en febrero + 15 días en septiembre) acreditado con F29 sin movimiento o ausencia de DTE; durante la pausa el terminal queda en **modo solo lectura**.
* **🖨️ Regalo de Fidelidad al Mes 6:** Al cumplir **6 mensualidades pagadas consecutivas** *(sin contar prueba gratuita ni mes exonerado)*, el local recibe gratis **1 Impresora Térmica 80mm nueva** o **1 Lector 1D/2D nuevo** de marca reconocida *(sujeto a stock mayorista; se garantiza marca y categoría, no modelo exacto; pasa a propiedad definitiva del cliente sin permanencia posterior; entrega presencial gratis en Rancagua y alrededores, envío por pagar a regiones)*.

---
## ⚡ Rendimiento y Benchmarks Reales

Medido con la suite `tests_aurapos3.py` (Python + PySide6 + SQLite WAL):

### Operación con catálogo grande (2.000 productos + 3.000 ventas)
| Perfil de Hardware | Escaneo + Repintado (p95) | Búsqueda FTS5 (p95) | Guardado Venta WAL (p50) | RAM Pico |
| --- | :---: | :---: | :---: | :---: |
| **Normal** *(CPU completa, carga lazy)* | 19.4–22.9 ms | 4.85–7.62 ms | 11.2 ms | **133.6 MB** *(89 MB priv.)* |
| **PC Antigua** *(2 núcleos, 45% CPU, GPU Soft)* | 24.8 ms | 7.36 ms | 10.2 ms | **134.1 MB** *(89.7 MB priv.)* |
| **Extremo Mínimo** *(1 núcleo, 15% CPU, GPU Soft)* | 23.0–27.6 ms | 7.69–9.48 ms | 12.4 ms | **137.9 MB** *(93.2 MB priv.)* |
| **Full UI cargada** *(todas las vistas y 9 tabs ERP)* | 20.1–26.1 ms | — | — | **192.9 MB** |

### Estrés anual (100.000 ventas + 200.000 ítems)
- **Throughput de escritura:** **125.1 ventas/seg** (`1.500` ventas en `11.99 s`).
- **Búsqueda FTS5:** `4.28 ms`.
- **Dashboard Hoy:** `14.41 ms` | **Dashboard Histórico (2 años):** `270.44 ms`.
- **Auditoría:** `3.00 ms`.
- **Exportación Excel BI (10 hojas, 100k filas):** `6.01 s` (RAM pico `272.7 MB`).
- **Backup ZIP en caliente (BD 1 año + CAF):** `1.94 s` (`6.27 MB`).

### Requisitos de Sistema
- **Mínimo funcional:** Windows 7 SP1 / 10 / 11 (x64), CPU 1–2 núcleos (1.4+ GHz), **2 GB RAM**, gráficos integrados/software *(Modo Rendimiento ON)*.
- **Recomendado producción:** Windows 10 / 11 (x64), CPU 2+ núcleos, **4+ GB RAM**, SSD.

---

### 🧩 Add-ons Modulares (Opcionales, independientes del Plan)

| Add-on | Estado | Valor Mensual | Descripción |
| :--- | :---: | :---: | :--- |
| **Libreta Inteligente de Fiados + Score** | ✅ Incluido | `0,0 UF` | Cuentas corrientes, score 0–100, anotación manual de botellas en libreta y cobro por WhatsApp. |
| **Packs, Combos y Ofertas 2x1** | ✅ Incluido | `0,0 UF` | Armado de combos con descuento atómico de inventario real. |
| **Boleta Electrónica SII (DTE 39/41)** | 🚀 Próximamente *(Incluida en Planes)* | `0,0 UF` | Emisión offline con timbre PDF417 (RSA-SHA1), semáforo CAF y RCOF diario. Activa desde el Día 1 de lanzamiento oficial. |
| **Módulo Botillería: ILA, +18 y Garantía Automática de Retornables** | 🧩 Add-on | `0,25 UF + IVA` | Popup automático de garantía al escanear retornables, patio de envases, verificación `+18` y tasas ILA F29. |
| **Notas de Crédito y Débito SII (DTE 61/56)** | 🧩 Add-on | `0,20 UF + IVA` | Emisión de referencias DTE 61/56 vinculadas a anulaciones o correcciones. |
| **Lista Mayorista WhatsApp en 1 Clic** | 🧩 Add-on | `0,10 UF + IVA` | Exportación instantánea de ítems en stock crítico hacia tu distribuidor. |
| **Control de Mermas y Pérdidas** | 🧩 Add-on | `0,10 UF + IVA` | Bajas auditadas por vencimiento, rotura o consumo interno de personal. |
| **Personalización Avanzada de Boleta** | 🧩 Add-on | `0,10 UF + IVA` | Logotipo monocromático ESC/POS en cabecera, redes sociales y pie dinámico. |
| **Integración Transbank POS** | ⏳ Próximamente | `0,15 UF + IVA` | Conexión directa por cable a pinpad bancario. |
| **Integración SmartPOS Mercado Pago Point** | ⏳ Próximamente | `0,15 UF + IVA` | Envío automático de montos al terminal inalámbrico Mercado Pago Point. |
| **Asistente Gerencial IA** | ⏳ Próximamente *(Incluido en Plan)* | — | Consultas gerenciales por texto/voz y proyección asistida. |

---

## ☁️ Respaldo, Continuidad Operativa y Soporte Transparente

* **Respaldos Locales Automáticos:** Copia diaria en caliente mediante SQLite Online Backup API + empaquetado `.zip` compactado (`VACUUM` + Compresión nivel 9) en `ProgramData`.
* **Respaldo Remoto Programable por el Dueño:** Desde **Ajustes**, cada local decide si activa el respaldo remoto y su periodicidad (`1h`, `6h`, `12h`, `24h` o semanal), con rotación semanal de 7 slots en **Supabase Storage** y respaldo ordenado por local.
* **Auto-Servicio y Soporte:** Incluye Auto-Reparador seguro (`PRAGMA integrity_check` + `REINDEX` sin borrar ventas), generador de informe técnico para soporte y **Buzón integrado de Reseñas Públicas (1 por local, pública o anónima, con Región y Comuna) y Reclamos/Consultas con Lista de Espera y Marcador de Efectividad (%)**.

---

<div align="center">
<sub>Desarrollado en Chile para el comercio real • <b>AuraPOS Enterprise</b></sub>
</div> real • <b>AuraPOS Enterprise</b></sub>
</div>
