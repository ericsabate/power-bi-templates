# Earthquakes
105,343 real earthquakes on a map made without a map visual, and five slices to see a plate sink.

## Open it
1. Unzip the folder in a short path, such as `C:\reports`. Long paths can stop Power BI Desktop from opening it.
2. Open `Earthquakes.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. In Desktop, use Ctrl+click on the menu. Once published, one click is enough.

## What to look at
- The map is a scatter chart: longitude on X, latitude on Y, and no axes. It needs no internet and no map licence.
- In Format > General, the number of data points is 10,000, the most a scatter chart can draw. The default is 3,500.
- `Kilometres along` is the distance to the trench. Both axes of the slice use the same scale, so the shape is real.
- `Top five` and `Energy bars` are SVG images written in DAX. There are no custom visuals.
- The numbers were compared with a separate calculation: 2,580 values, none different.

## Use your own data
1. In Power Query, change the source of `Quake`. Any list with a latitude and a longitude works: shops, deliveries, faults.
2. Change the groups in `Depth` and `Strength` for yours, such as a type of shop and its size.
3. If your points are not around the Pacific, remove the 360 added in the step of `Longitude`.

## Good to know
- Source: U.S. Geological Survey, ANSS Comprehensive Earthquake Catalog, magnitude 5 or more, 1900 to 2025. Public domain. The data is inside the file and does not update by itself.
- Places were shortened to a country or a sea. 820 earthquakes say Elsewhere.
- Before 1970 many small earthquakes are missing. The straight lines at 10 and 33 km are depths that could not be measured well.
- Both pages have a layout for phones, for the Power BI app. To change it: View > Mobile layout.
- It is for learning. Do not use it to assess risk.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. The earthquakes are real, from the U.S. Geological Survey, and they are in the public domain. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
