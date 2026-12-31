# Project Portfolio
Which projects will end late, what moves if a task slips, and what it costs. The data is fictional.

## Open it
1. Unzip the folder in a short path, such as `C:\reports`. Long paths can stop Power BI Desktop from opening it.
2. Open `Project Portfolio.pbip` in a recent Power BI Desktop. Tested with version 2.161.
3. Select Refresh. The project ships without a data cache, so visuals are empty until you do.
4. In Desktop, use Ctrl+click on the menu. Once published, one click is enough.

## What to look at
- `Schedule`, in Power Query: works out when each task ends, with working days, holidays and the work left to do.
- `Chain`: every task that a late one can move, and the free days on the way. DAX has no recursion, and with this table it does not need it.
- `New end`: the date of a project if a task slips. Four lines.
- `Plan bar` and `Months of the plan`: the plan with its lines between tasks. They are SVG images written in DAX, in a normal table.
- `Building tile`: each building cut at the height of the work done.
- The numbers were compared with a separate calculation, delay by delay: 4,216 values, none different.

## Use your own data
1. In Power Query, change the source of `Task list`: one row for each task. In `After`, write the keys of the tasks that must end before it, with commas.
2. In `Project`, write who leads it, the promised date, what a late day costs, the reserve and a building. In `Team`, in how many places each team can work at once.
3. In `Cost`, what you have paid. In `Risk`, what can still go wrong.
4. In the parameter `Status date`, the day the progress was written down. In `Holiday`, the free days of your city.
5. Refresh, and choose a task on the page What if. The one saved in the file is from the example.
6. Another currency: in TMDL view, replace the € sign with yours.

## Good to know
- One kind of link: a task starts when the ones before it end. For a wait, add a task with its days.
- It warns you when a team is needed in too many places. It does not move the tasks for you.
- What if lists the tasks under way or ready to start. To see all the unfinished ones, remove the filter `Step` of that slicer.
- Tested with 980 tasks in 80 projects: it refreshed in about 3 seconds on a desktop computer.
- Every page has a layout for phones, for the Power BI app. The menu is not there, because the app has its own. To change it: View > Mobile layout.

## Terms
Free to use and adapt in your own personal or work projects. Please do not resell the files themselves.
Provided as is, with no warranty. All data is fictional. Made by Eric Sabaté Muga: https://ericsabate.com
Power BI and Microsoft Fabric are trademarks of Microsoft. This is an independent project.
