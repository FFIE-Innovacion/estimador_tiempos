# SIEP-IA · Tablero de tiempos PERT para Estructuración (F8-T09)

Sitio estático (HTML + JavaScript, sin servidor ni librerías externas) para consultar los escenarios PERT de plazo inicial, inicio de obra y finalización de obra (calendario y neta de suspensiones) por nivel (llave, proyecto, contrato), detalle de intervención, departamento y monto, y descargar el informe del caso y los insumos.

## Contenido

| Archivo | Qué es |
|---|---|
| `index.html` | Tablero (pestañas: escenarios del caso, consulta por departamento, ventana histórica, metodología, diccionario, descargas) |
| `datos.js` | Datos agregados generados por `analisis/pert_dashboard.py` (no editar a mano) |
| `descargas/` | Libro Excel con calculadora, diccionario, nota metodológica y CSV agregados |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll |

Abre directamente con doble clic en `index.html` (no requiere servidor).

## Actualizar con un nuevo corte

Desde Anaconda Prompt, en la carpeta `F8_Panel_Consolidado_KPI`, después de correr el pipeline F8:

```
actualizar_tablero_pert.bat
```

que ejecuta en orden:

```
python analisis\pert_tiempos.py
python analisis\pert_contraste.py
python analisis\pert_excel.py
python analisis\pert_diccionario.py
python analisis\pert_dashboard.py
```

## Publicar en GitHub Pages

1. Cree un repositorio (recomendado: **privado** de la organización FFIE) y suba el contenido de esta carpeta (`index.html`, `datos.js`, `descargas/`, `.nojekyll`, `README.md`).
2. En el repositorio: Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
3. Visibilidad: con GitHub Free, Pages solo funciona con repositorios públicos; con Pro o Team se puede publicar desde un repositorio privado, pero el sitio es público; con Enterprise Cloud se puede restringir el sitio a miembros de la organización (Pages → Visibility: Private).

Paso a paso completo (navegador, GitHub Desktop o git; actualización por corte; verificación y problemas frecuentes): `MANUAL_PUBLICACION.md`.

## Gobierno de datos

- Solo se publican tablas **agregadas**: no incluye `01_base_unidades.csv` (trae llaves MEN y números de contrato), ni nombres de personas, sedes, instituciones o contratistas.
- Valores con n < 5 suprimidos; PERT solo con n ≥ 15 (si no, región o nacional).
- Según las reglas del proyecto SIEP-IA, publicar requiere aprobación expresa del director y, si el sitio será público, de la instancia de la entidad que autoriza la divulgación de información.
- Estimaciones históricas de apoyo: no reemplazan el cronograma del estructurador ni la revisión técnica.
