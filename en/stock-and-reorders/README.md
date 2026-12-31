# Stock and Reorders
What to order today, how much, and which products run out before the order arrives. The data is fictional.

## Open it
1. Unzip the folder in a short path, such as `C:\reports`. Long paths can stop Power BI Desktop from opening it.
2. Open `Stock and Reorders.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. In Desktop, use Ctrl+click on the menu. Once published, one click is enough.

## What to look at
- `Order kilos`: the reorder point rule, product by product, rounded up to whole sacks.
- `Just in case`: the safety stock. It mixes two surprises: sales that jump and suppliers that come late.
- `Jar`: the picture of the full jar cut at the real level, with a mark at the order point. It is an SVG written in DAX.
- `Stock if you order` and `Stock if you do not`: the next 8 weeks, one line for each choice.
- The numbers were compared with a separate calculation: 950 values, none different.

## Use your own data
1. In Power Query, change the source of `Sales`, `Stock`, `Incoming` and `Delivery`. Keep the column names. Kilos can be units, boxes or litres.
2. In `Product`, write the cost, the price and the size of a sack. In `Supplier`, the days they promise.
3. In `Assumptions`, write how often you order and when stock counts as asleep.
4. The pictures are in `Family[Picture]`. Use a web address or your own image as text.

## Good to know
- It uses the last 90 days. It does not know about seasons, offers or expiry dates.
- Safety stock assumes that sales vary in a normal way. Check by hand the products that sell very little.
- A customer who finds no stock counts as a lost sale, not as a late one.
- Every page has a layout for phones, for the Power BI app. The menu is not there, because the app has its own. To change it: View > Mobile layout.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
