# Práctica: de col a row-cols

## 1. ¿Cuántas veces has escrito clases de breakpoint en el paso 1 y cuántas en el paso 2?
Paso 1:Las clases de breakpoint (`col-md-6 col-lg-4`) 6 veces, una en cada columna.
Paso 2:Las clases de breakpoint (`row-cols-1 row-cols-md-2 row-cols-lg-3`) 1 vez, directamente en la fila (`.row`), dejando solo (`col`) en cada columna.

## 2. ¿Qué ventaja tiene row-cols si la lista tiene 30 elementos en vez de 6?
Con (`row-cols`) solo necesitas escribir/modificar las clases de distribución sin importar si hay 6 o 30 elementos. Si cambia el diseño (por ejemplo, añadir `row-cols-xl-4`), editas una sola línea en vez de 30, reduciendo repetición y posibles errores en algún elemento.

## 3. En la versión con row-cols, pon col-12 en una sola columna. ¿Qué ocurre y por qué?
Esa columna pasa a ocupar todo el ancho de la fila (las 12 lineas), desplazando al resto de elementos a la siguiente línea. Ocurre porque las clases específicas (`col-`) en una columna tienen prioridad sobre (`row-cols`) en la fila, forzando el ancho de esa columna concreta.

## 4. ¿En qué caso es mejor usar col-* en cada columna? Pon un ejemplo.
Es mejor usar (`col-`) en cada columna cuando los elementos no tienen el mismo ancho o cuando necesitas que ciertas columnas ocupen distinto espacio dentro de la misma fila (rejillas asimétricas).

