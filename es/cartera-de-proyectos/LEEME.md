# Cartera de Proyectos
Qué proyectos acabarán tarde, qué se mueve si una tarea se retrasa y cuánto cuesta. Los datos son ficticios.

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`. Con rutas largas, Power BI Desktop puede no abrirlo.
2. Abre `Cartera de Proyectos.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. En Desktop, usa Ctrl+clic en el menú. Una vez publicado, basta un clic.

## En qué fijarte
- `Schedule`, en Power Query: calcula cuándo acaba cada tarea, con días laborables, festivos y el trabajo que falta.
- `Chain`: todas las tareas que puede mover una que se retrasa, y los días libres por el camino. DAX no tiene recursividad y con esta tabla no la necesita.
- `New end`: la fecha de un proyecto si se retrasa una tarea. Cuatro líneas.
- `Plan bar` y `Months of the plan`: el plan con las líneas entre tareas. Son imágenes SVG escritas en DAX, dentro de una tabla normal.
- `Building tile`: cada edificio, cortado a la altura de la obra hecha.
- Las cifras se compararon con un cálculo aparte, retraso a retraso: 4.216 valores, ninguno distinto.

## Usa tus datos
1. En Power Query, cambia el origen de `Task list`: una fila por tarea. En `After`, escribe con comas los números de las tareas que tienen que acabar antes.
2. En `Project`, escribe quién lo dirige, la fecha prometida, lo que cuesta un día de retraso, la reserva y un edificio. En `Team`, en cuántos sitios puede trabajar cada equipo a la vez.
3. En `Cost`, lo que has pagado. En `Risk`, lo que todavía puede salir mal.
4. En el parámetro `Status date`, el día en que se anotó el avance. En `Holiday`, los festivos de tu ciudad.
5. Actualiza y elige una tarea en la página ¿Y si? La que viene guardada es la del ejemplo.
6. Otra moneda: en la vista TMDL, cambia el signo € por el tuyo.

## Conviene saber
- Hay un solo tipo de enlace: una tarea empieza cuando acaban las anteriores. Para una espera, añade una tarea con sus días.
- Te avisa cuando un equipo hace falta en demasiados sitios. No mueve las tareas por ti.
- La página ¿Y si? muestra las tareas en marcha o listas para empezar. Para ver todas las que faltan, quita el filtro `Step` de esa segmentación.
- Probado con 980 tareas en 80 proyectos: se actualizó en unos 3 segundos en un ordenador de sobremesa.
- Cada página tiene su diseño para el móvil, para la app de Power BI. No lleva el menú, porque la app ya tiene el suyo. Para cambiarlo: Ver > Diseño para móviles.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
