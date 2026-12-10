# SIEP-IA · Estimador de tiempos de obra (PERT)

Tablero estático para Estructuración del FFIE. Base maestra de tiempos versión 1.3, corte 2026-12-07: 579 contratos de obra terminados (aptos para PERT) de 1006.

- `index.html`: tablero (sin dependencias externas).
- `datos.js`: datos del tablero, generado por `generar_tablero.py` desde la base maestra. Una fila por contrato apto con detalle, región natural, plazo inicial, real con y sin suspensiones, días suspendidos, monto redondeado a 10 millones y año de inicio. **No contiene** números de contrato, llaves, sedes, instituciones, contratistas ni departamento.
- `descargas/`: tablas agregadas.

Para actualizar: ejecute `ejecutar_base_tiempos.bat` en la carpeta portable (genera la base, el descriptivo y esta carpeta) y suba el contenido de `tablero\` al repositorio.
