# Turno de Noche
Un proyecto de Power BI que responde a una pregunta: ¿cuántos muelles extra abrimos esta noche?

## Cómo abrirlo
1. Descomprime la carpeta en una ruta corta, por ejemplo `C:\informes`.
2. Abre `Turno de Noche.pbip` con un Power BI Desktop reciente. Probado con la versión 2.161.
3. Pulsa Actualizar. El proyecto no incluye datos guardados y los gráficos salen vacíos hasta que lo haces.
4. Elige un escenario y un número de muelles extra.

## En qué fijarte
- `Trucks queuing`: una cola que pasa de una hora a otra, en DAX y sin recursividad.
- `Smallest fix`: busca objetivo en una medida. Prueba todas las opciones y devuelve la primera que funciona.
- `Night picture`: el gráfico principal, dibujado con una medida. La curva continua es la cola con tu decisión, la de puntos es la cola si nadie actúa y cada icono es un camión.
- `Advice`: el título de la página es una medida. Dice con palabras qué hacer.
- `Assumptions`: todas las cifras de las que depende la simulación, en una tabla que se ve en el informe.

## Usa tus datos
1. En Power Query, sustituye la consulta de `Arrivals` por la tuya. Conserva las columnas Scenario, Hour key y Trucks due (hour).
2. `Hour key` debe ser 1, 2, 3... sin saltos.
3. Cambia los valores de `Assumptions`, pero no sus nombres: las medidas los usan.
4. La imagen de cada escenario está en `Scenario[Picture]`: una dirección web o una imagen en texto.

## Límites
Calcula hora a hora, supone que el turno empieza sin cola y que todos los muelles descargan al mismo ritmo.
Las dos páginas tienen diseño para el móvil, para la app de Power BI. El dibujo de la noche no está, porque es demasiado ancho. Para cambiarlo: Ver > Diseño para móviles.
Las tablas, columnas y medidas tienen el nombre en inglés.

## Condiciones
Puedes usarlo y adaptarlo gratis en tus proyectos personales o de trabajo. Por favor, no revendas los archivos.
Se entrega tal cual, sin garantía. Todos los datos son ficticios. Hecho por Eric Sabaté Muga: https://ericsabate.com/es/
Power BI y Microsoft Fabric son marcas de Microsoft. Este es un proyecto independiente.
