# Production and Stops
Which stop to fix first, and how many more pieces you would get. The data is fictional.

## Open it
1. Unzip the folder in a short path, such as `C:\reports`. Long paths can stop Power BI Desktop from opening it.
2. Open `Production and Stops.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. In Desktop, use Ctrl+click on the menu. Once published, one click is enough.

## What to look at
- `Factory`, in Power Query: cuts each stop by hour, finds the step that sets the pace and runs the week again without each cause.
- `Pieces lost`: the finished pieces that a cause kept from leaving. Compare it with `Pieces by its minutes`, which forgets the other steps.
- `Line OEE`: the OEE of the step that sets the pace, hour by hour. The others wait for it.
- `Hour tile` and `Plan stairs`: the hours of the week as tiles, and the plan as steps. They are SVG images written in DAX.
- `Drawing`: eight machines. In `Machine list` you choose one for each step.
- The numbers were compared with a separate calculation: 24,697 values, none different.

## Use your own data
1. In Power Query, change the source of `Stop list`: one row each time a machine stops, with when it started, when it ended and why. The waits count too: a machine that waits for another one, or that has no room after it.
2. In `Production list`, what each machine made and how many were bad. By hour, by shift or by order.
3. In `Machine list`, the machines in the order of the line, the pieces of a perfect hour, how many fit before the step, and a drawing. Two rows with the same step work side by side.
4. In `Reason list`, `Shift list`, `Closed days` and `Product list`, your reasons, your shifts, your days off, and the speed and the margin of each product.
5. In the measure `Unit`, the name of what you make. In `OEE goal`, your goal. In the parameter `Weeks to read`, how many weeks you want to see.
6. Another currency: in TMDL view, replace the € sign with yours.

## Good to know
- The guide page says how many rows cannot be used, and why.
- It works hour by hour, so it can miss short waits inside an hour. The sample was made minute by minute: the finished pieces of a week came out less than 1% apart.
- Each cause is worked out alone, so two of them do not add up. For several, use the plan.
- All the lines share the same shifts.
- With 6,451 stops in two lines and eight weeks, it refreshed in less than half a minute on a desktop computer.
- Every page has a layout for phones, for the Power BI app. The menu is not there, because the app has its own. To change it: View > Mobile layout.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
