# SIEP-IA · Estimador de tiempos de obra (PERT)

Tablero estático para Estructuración del FFIE. Base maestra de tiempos versión 1.5, corte 2026-12-07. Base de cálculo: pestaña llaves depurada
(3686 filas llave × contrato de 864 contratos terminados; filtro por rol).

- `index.html`: tablero (sin dependencias externas).
- `datos.js`: datos del tablero, generado por `generar_tablero.py`. Una fila por llave × contrato con rol, detalle, región natural, plazo inicial,
  real con y sin suspensiones, días suspendidos, montos redondeados a 10 millones, año de inicio y un número de contrato anónimo (aleatorio).
  **No contiene** números de contrato, llaves, sedes, instituciones, contratistas ni departamento.
- `descargas/`: tablas agregadas.

Para actualizar: ejecute `ejecutar_base_tiempos.bat` en la carpeta portable; deja esta carpeta en `tablero\` y el paquete
`salidas\SIEP-IA_Tablero_GitHub_20261207.zip`. Suba su contenido al repositorio (o configure REPO_GITHUB en el .bat).
