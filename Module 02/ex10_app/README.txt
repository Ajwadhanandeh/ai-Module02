Magrathea Move Planner

HOW TO USE IT
- Double-click index.html: it opens in your browser, no internet connection needed.
- The countdown at the top shows the days, hours, minutes and seconds left until moving day: Friday 15 January 2027 at 8:00 am (exactly 5 weeks after 11 December 2026, the day I made the app).
- Type a task in the box and click "Add" (or press Enter).
- Tick the box next to a task when it is done: it is crossed out and the progress bar goes up.
- Click "Delete" to remove a task.
- The tasks are saved in the browser: close the page, open it again, and they are still there (as long as you use the same browser on the same computer).
- It also works on a narrow window or a phone: the countdown switches to 2 x 2 boxes and the "Add" button goes under the text box.

WHAT I HAD TO ASK THE AI TO FIX
- The move date: I had to give the AI today's date (11 December 2026) and ask for the exact date 5 weeks later at 8 am (15 January 2027, 8:00), instead of letting it guess the date.
- Tasks disappeared when I reopened the page: I asked it to save them in the browser (localStorage) and to reload them when the page opens.
- On a phone-width window, the 4 countdown boxes were squeezed and the numbers were cut: I asked for a 2 x 2 layout on small screens, and for the "Add" button to go under the text box.
- The progress bar showed "NaN%" when the list was empty: I asked it to show 0% when there are no tasks.
- Everything had to stay in a single file with no external fonts or libraries, so that it works without an internet connection.