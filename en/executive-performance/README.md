# Executive Performance
A monthly results report: sales, profit and loss, and products, against budget and last year.

## Open it
1. Unzip the folder in a short path, such as `C:\reports`. Long paths can stop Power BI Desktop from opening it.
2. Open `Executive Performance.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. In Desktop, use Ctrl+click on the menu and the Filters button. Once published, one click is enough.

## What to look at
- `Headline`: the title of the page is a measure. It states the result, the gap and the change in one sentence.
- `Time view`: a calculation group. One switch changes every number to month, year to date or last 12 months.
- `Statement`: each row is a line of the profit and loss. Add a row to add a cost account.
- The photo buttons filter the page. They are the native button slicer with an image column.
- The arrows, bars and small trends are SVG images written in DAX. There are no custom visuals.

## Use your own data
1. In Power Query, change the source of `Sales` and `Costs`. Keep the column names.
2. `Region`, `Channel` and `Product` are the lists behind the filters. Their keys must match.
3. Add budget to the same rows. If you have it by month only, split it before loading.
4. The photos are in `Product[Category image]`. Use a web address or your own image as text.
5. In View > Themes you can import another theme. Colours of the images are in the measures of folder 6 Images.

## Good to know
- Green is good for profit and orange is bad. A cost over budget is orange even though the number is bigger.
- Operating costs are not split by product. If you select a product, operating profit is blank.
- Every page has a layout for phones, for the Power BI app. The menu is not there, because the app has its own. To change it: View > Mobile layout.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
