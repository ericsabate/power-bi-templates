# Producción y Paradas
Qué parada arreglar primero y cuántas piezas más tendrías. Los datos son ficticios.

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`. Con rutas largas, Power BI Desktop puede no abrirlo.
2. Abre `Produccion y Paradas.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. En Desktop, usa Ctrl+clic en el menú. Una vez publicado, basta un clic.

## En qué fijarte
- `Factory`, en Power Query: corta cada parada por horas, busca el paso que marca el ritmo y repite la semana sin cada causa.
- `Pieces lost`: las piezas terminadas que una causa dejó sin salir. Compárala con `Pieces by its minutes`, que olvida los demás pasos.
- `Line OEE`: el OEE del paso que marca el ritmo, hora a hora. Los demás lo esperan.
- `Hour tile` y `Plan stairs`: las horas de la semana como baldosas y el plan como escalones. Son imágenes SVG escritas en DAX.
- `Drawing`: ocho máquinas. En `Machine list` eliges una para cada paso.
- Las cifras se compararon con un cálculo aparte: 24.697 valores, ninguno distinto.

## Usa tus datos
1. En Power Query, cambia el origen de `Stop list`: una fila cada vez que para una máquina, con cuándo empezó, cuándo acabó y por qué. Las esperas también cuentan: una máquina que espera a otra o que no tiene sitio detrás.
2. En `Production list`, lo que hizo cada máquina y cuántas salieron mal. Por hora, por turno o por pedido.
3. En `Machine list`, las máquinas en el orden de la línea, las piezas de una hora perfecta, cuántas caben antes del paso y un dibujo. Dos filas con el mismo paso trabajan en paralelo.
4. En `Reason list`, `Shift list`, `Closed days` y `Product list`, tus motivos, tus turnos, tus días cerrados y la velocidad y el margen de cada producto.
5. En la medida `Unit`, el nombre de lo que haces. En `OEE goal`, tu objetivo. En el parámetro `Weeks to read`, cuántas semanas quieres ver.
6. Otra moneda: en la vista TMDL, cambia el signo € por el tuyo.

## Conviene saber
- La página de guía dice cuántas filas no sirven y por qué.
- Trabaja hora a hora, así que puede perderse esperas cortas dentro de una hora. El ejemplo se hizo minuto a minuto: las piezas terminadas de una semana salieron con menos de un 1% de diferencia.
- Cada causa se calcula sola, así que dos no se suman. Para varias, usa el plan.
- Todas las líneas comparten turnos.
- Con 6.451 paradas en dos líneas y ocho semanas, se actualizó en menos de medio minuto en un ordenador de sobremesa.
- Cada página tiene su diseño para el móvil, para la app de Power BI. No lleva el menú, porque la app ya tiene el suyo. Para cambiarlo: Ver > Diseño para móviles.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
