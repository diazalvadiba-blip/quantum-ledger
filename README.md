# Quantum Ledger

**Bitácora de trading de código abierto para registrar operaciones y revisar tu proceso.**

Quantum Ledger es una aplicación web estática en español. Permite registrar operaciones, filtrar por activo y período, revisar métricas y gráficos, simular crecimiento compuesto y exportar o importar copias de seguridad.

> Proyecto personal en etapa inicial. No afirmamos tener usuarios, descargas, dependencias externas ni colaboradores hasta contar con evidencia pública verificable.

## Probar la aplicación

Abre [`index.html`](index.html) en una versión reciente de Chrome, Edge o Firefox. La interfaz carga Tailwind CSS, Chart.js, jsPDF, jsPDF-AutoTable, Tone.js y fuentes desde CDN, así que se necesita conexión a internet para cargar esas dependencias.

## Funciones actuales

- Registro de operaciones con activo, dirección, resultado, riesgo, importes, horario, setup y enlaces a capturas.
- Portafolios múltiples y filtros por mes y año.
- Resumen de balance neto, pips, win rate, profit factor, Sharpe simplificado, drawdown y rachas.
- Gráficos de rendimiento y simulación de crecimiento compuesto.
- Dictado por voz en navegadores compatibles.
- Exportación de reportes a PDF y copias de seguridad JSON; importación de copias JSON.
- Persistencia en `localStorage` del navegador, sin cuenta ni servidor.
- Se inicia con la bitácora vacía; no incluye operaciones personales ni estadísticas de ejemplo.

## Privacidad y límites

Los datos de operaciones se guardan en el almacenamiento local del navegador. No hay sincronización entre dispositivos ni copia de seguridad automática. Exporta regularmente un respaldo JSON y guárdalo en un lugar seguro. Si borras los datos del navegador, puedes perder tus registros.

Las métricas describen los datos que ingresas y algunas son aproximaciones. El Sharpe de esta versión no está anualizado ni ajustado por tasa libre de riesgo; la simulación no representa resultados futuros ni condiciones reales de un bróker. Quantum Ledger es una herramienta de registro y aprendizaje, no asesoría financiera ni una plataforma de ejecución de órdenes.

## Cómo contribuir

Lee [`CONTRIBUTING.md`](CONTRIBUTING.md), busca un issue abierto o crea uno para conversar sobre cambios grandes. Las mejoras que más ayudan ahora son validación de datos, pruebas automatizadas de métricas, exportación CSV, accesibilidad y traducciones.

Las contribuciones deben ser originales, útiles para otros traders y enviadas desde cuentas reales. No participamos en intercambios de estrellas, contribuciones automáticas, pull requests triviales ni actividad diseñada para inflar métricas.

## Licencia

El código del proyecto se distribuye bajo la licencia MIT; consulta [`LICENSE`](LICENSE). Las dependencias de terceros mantienen sus propias licencias.

## English

Quantum Ledger is an early-stage, Spanish-language static web app for recording trades and reviewing a trading process. It stores records in the browser, offers portfolio and period filters, analytics, charts, compound-growth scenarios, PDF reports, and JSON backups. It does not connect to brokers, sync data, or execute trades. See the privacy, metric, and financial-use limitations above before relying on any output.
