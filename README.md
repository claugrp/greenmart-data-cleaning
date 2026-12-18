# Limpieza y transformación de datos de GreenMart

**Autor:** Claudio Grondona Pérez

**Herramientas:** Python, pandas y Jupyter Notebook.

## Descripción del proyecto

Este proyecto consiste en la limpieza y normalización de datos de la empresa «GreenMart».

El conjunto de datos consta de **11 columnas y 10.400 filas**. Era necesario filtrar las filas duplicadas, eliminar o corregir las inconsistencias con datos nulos, estructurar algunos campos y normalizar su formato, de modo que los datos numéricos fueran consistentes y el conjunto quedara listo para el análisis.

La limpieza de datos es una de las fases clave de cualquier análisis o preparación para *machine learning*. En los datos de partida se detectaron valores nulos, registros duplicados, tipos de datos incorrectos y valores atípicos extremos que podían distorsionar la realidad de la tienda.

## Proceso de limpieza y decisiones clave

### 1. Gestión de duplicados

Se encontraron **367 filas totalmente duplicadas**. En una empresa de venta al público y al por mayor esto podría ser posible, pero los datos carecen de un identificador de la compra (número de transacción, ticket u hora), por lo que no se puede garantizar que fueran copias legítimas. Por ello se decidió eliminarlas, teniendo en cuenta el bajo impacto de su desaparición.

### 2. Tratamiento de valores nulos

- En las columnas de texto, las líneas con fallos se preservaron sustituyendo el valor ausente por «desconocido» (afecta, por ejemplo, a nombre y ciudad). La decisión se basa en que esos registros siguen siendo útiles desde el punto de vista de ventas y financiero: se deja en segundo plano el «quién» para centrarse en el «cuánto».
- En los bloques financieros, como el gasto total, se eliminó de forma sistemática un **7 % de los datos** que presentaba un patrón de errores donde faltaban datos críticos.

### 3. Estandarización

- Todos los campos de texto se normalizaron en minúsculas para evitar espacios en blanco y versiones distintas de una misma palabra.
- El campo de fecha de compra se convirtió a formato `datetime`, lo que facilita filtrar por días, meses o años.

### 4. Anomalías y validación

Se realizó un análisis de anomalías y una validación matemática de algunos campos:

- Se eliminaron **14 registros** que eran claramente errores (por ejemplo, compras de 3.200 € en leche sin ningún dato del cliente).
- Se mantuvieron **96 compras «sospechosas»** con más de 100 unidades de algún artículo, porque podrían corresponder a un mayorista y el resto de sus datos era, en principio, correcto.
- Se confirmó que en el **100 % de los registros** el total gastado coincide con el precio por la cantidad.

## Estado final y conclusiones

- Ausencia total de valores nulos en el conjunto final.
- Los productos «orgánicos» son el motor principal de ingresos, por lo que conviene prestar atención al cuidado de sus líneas de venta.
- La categoría «snack» presenta una alta rentabilidad por unidad vendida; se sugiere colocarla en lugares estratégicos, como la línea de caja o la venta cruzada.
- La categoría «dairy» atrae volumen aunque genera menos ingresos; ese cliente que acude por este producto es un comprador potencial de otros artículos, por lo que se recomienda usarlo como reclamo para impulsar otras áreas.

## Contenido del repositorio

- `notebooks/`: cuaderno de Jupyter con el proceso de limpieza.
- `reports/`: informe del proyecto en PDF.
- `data/`: datos del proyecto.
