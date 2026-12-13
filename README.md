# Análisis de Campaña Bancaria y Clientes (EDA)

Este proyecto revisa los datos de una campaña bancaria y las fichas de los clientes para ver qué suele llevar a que una persona acepte el producto (`y` = `"yes"`) y qué no. La idea no es solo mirar números sueltos, sino entender **qué pasa, por qué ocurre y qué se podría hacer**.

## Cómo está ordenado el proyecto
- `Data/raw/`: los archivos originales tal cual venían (`bank-additional.csv` y `customer-details.xlsx`).
- `Data/processed/`: el archivo ya limpio y unido (`bank_clientes_limpio.csv`) para no tener que repetir toda la limpieza cada vez.
- `outputs/`: las imágenes de los gráficos (`tasa_yes_por_contacto.png`, `tasa_yes_por_poutcome.png` y `income_por_y.png`).
- `Src/`: el cuaderno de Python donde se hizo todo (`Eda_bancario.ipynb`).

## Qué se limpió y por qué 
- **Uní las hojas del Excel de clientes (`2012`, `2013` y `2014`):** se juntaron en una sola tabla y se añadió `anio_hoja` para saber de qué hoja venía cada cliente.
- **Crucé clientes con la campaña (`left join` por el identificador):** se tomaron las `43,000` filas de la campaña como base y se les pegaron los datos del cliente sin duplicar filas ni perder registros de la campaña.
- **Quité columnas repetidas o de índice (`Unnamed: 0_x`, `Unnamed: 0_y`, `ID`):** se borraron para no tener columnas duplicadas que estorban al mirar la tabla.
- **Arreglé números con coma (`cons.price.idx`, `cons.conf.idx`, `euribor3m`, `nr.employed`):** venían escritos con coma en vez de punto, así que Python los leía como texto. Se cambió la coma por punto y se pasaron a número (`float64`) para poder trabajar con ellos (usando `errors="coerce"` por si aparecía algún valor raro).
- **Respeté nulos  `pdays == 999`:** no se inventaron datos donde faltaban, y se tuvo en cuenta que `999` en `pdays` significa *"no contactado antes"*, no `999` días reales.
- **Guardar el CSV limpio:** se guardó en `Data/processed/bank_clientes_limpio.csv` sin columna extra de índice (`index=False`) para tenerlo listo y limpio.

## Hallazgos: 

### 1. Casi 9 de cada 10 dicen que no (`11.27%` de `"yes"`)
- **Qué pasa:** de los `43,000` registros, el `88.73%` (`38,156`) termina en `"no"` y solo el `11.27%` (`4,844`) termina en `"yes"`.
- **Por qué:** en campañas telefónicas o comerciales de bancos es muy habitual que la mayoría rechace la oferta a la primera.
- **Qué hacer:** no medir el éxito como si fuera un 50/50, sino fijarse en qué grupos o canales suben bastante por encima de ese `11.27%` base.

### 2. El móvil convierte casi el triple que el teléfono fijo
- **Qué pasa:** contactar por `cellular` da un `14.74%` de `"yes"`, mientras que por `telephone` se queda en `5.16%`.
- **Por qué:** el móvil suele acompañar más a la persona y es más fácil que atienda o responda en un momento oportuno que un teléfono fijo.
- **Qué hacer:** dar prioridad al contacto por `cellular` siempre que esté disponible, sobre todo cuando se parte de cero.

### 3. Si ya dijeron que sí antes (`SUCCESS`), la tasa se dispara (`65.32%`)
- **Qué pasa:** los clientes con resultado anterior `SUCCESS` alcanzan un `65.32%` de `"yes"`, frente al `14.23%` de `FAILURE` y al `8.82%` de `NONEXISTENT` (una diferencia de `56.5` puntos porcentuales frente a quienes no tenían campaña previa).
- **Por qué:** quien ya confió y aceptó una propuesta anterior ya conoce el banco y está mucho más predispuesto que alguien sin historial previo.
- **Qué hacer:** priorizar primero los contactos con historial `SUCCESS` y tratar con otro enfoque (y más paciencia) los casos `NONEXISTENT`.

### 4. Cruzando campaña anterior (`poutcome`) y canal (`contact`)
- **Qué pasa:** cuando hay historial `SUCCESS`, tanto `cellular` (`65.41%`) como `telephone` (`64.15%`) convierten por encima del 64%. En cambio, cuando no hay historial (`NONEXISTENT`), `cellular` (`11.72%`) más que duplica a `telephone` (`4.62%`). En `FAILURE`, `cellular` (`14.46%`) también supera a `telephone` (`11.32%`).
- **Por qué:** si el cliente ya viene con un `"sí"` previo, el canal importa menos porque ya hay interés; si no hay historial, el teléfono fijo se queda muy frío.
- **Qué hacer:** usar `cellular` como primera opción en contactos nuevos (`NONEXISTENT`) o de recuperación (`FAILURE`), y no descartar a un cliente `SUCCESS` solo por el canal si ya está en lista.

### 5. El nivel de ingresos (`Income`) por sí solo apenas cambia
- **Qué pasa:** la mediana de ingresos es `93,206.5` en `"no"` y `92,144.5` en `"yes"` (y las medias también son muy cercanas: `93,324.6` frente a `92,584.3`).
- **Por qué:** tener más o menos ingresos en este dataset no garantiza que alguien quiera o no quiera contratar el producto de la campaña.
- **Qué hacer:** no usar `Income` como filtro principal para decidir a quién llamar; apoyarse mucho más en el historial previo y en el canal de contacto.