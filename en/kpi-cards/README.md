# KPI cards
A Power BI project with one number in 8 KPI cards. Each card is one DAX measure that returns a drawing (SVG).

## Open it
1. Unzip the folder. Do not open it from inside the zip.
2. Open `KPI cards.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so the cards are empty until you do.
4. Choose a channel or a quarter, and see how the cards change.

Two cards look at the whole year: what is still to go and what is needed each month. The quarter buttons do not change them (Format, Edit interactions).

## Take a card to your report
1. Copy the measures `Revenue`, `Plan`, `Revenue last year`, `Plan of the year` and `Period`, and change their tables and columns for yours.
2. Copy the measure of the card. Its data category has to be Image URL.
3. Add an Image visual. In Format, Style, Image source, choose Select from data and pick the measure.
4. Show one year on the page.

The guide with every step: https://ericsabate.com/power-bi-kpi-cards.html

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
