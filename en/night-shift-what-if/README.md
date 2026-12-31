# Night Shift What-if
A Power BI project that answers one question: how many extra dock doors do we open tonight?

## Open it
1. Unzip the folder. Do not open it from inside the zip.
2. Open `Night Shift What-if.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. Pick a scenario and a number of extra doors.

## What to look at
- `Trucks queuing`: a queue that carries over from hour to hour, in DAX, without recursion.
- `Smallest fix`: goal seek in a measure. It tries every option and returns the first one that works.
- `Night picture`: the main chart, drawn by a measure. The solid curve is the queue with your decision, the dotted one is the queue if nobody acts, and each icon is a truck.
- `Advice`: the title of the page is a measure. It says what to do, in words.
- `Assumptions`: every number the what-if depends on, in one table and visible in the report.

## Use your own data
1. In Power Query, replace the query of `Arrivals` with yours. Keep the columns Scenario, Hour key and Trucks due (hour).
2. Keep `Hour key` as 1, 2, 3... with no gaps.
3. Update the values in `Assumptions`.
4. The picture of each scenario is in `Scenario[Picture]`: a web address or an image as text.

## Limits
It works hour by hour, assumes the shift starts with no queue and that every door unloads at the same speed.
The Logistics Tower demo simulates in finer steps, so some of its figures differ slightly.
Both pages have a layout for phones, for the Power BI app. The picture of the night stays out, because it is too wide. To change it: View > Mobile layout.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
