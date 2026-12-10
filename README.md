# Water fast log

A single-page tracker for a 60-day water fast. Open `index.html` in any browser, no install or build step needed.

## What it tracks

- **Weight:** one weigh-in per day, with the time you weighed.
- **Water:** quick-add buttons (250 / 500 / 750 ml or 8 / 12 / 16 oz) or a custom amount, each with a time. A glass and a progress bar fill toward your daily goal (2.7 L, the recommended daily water for women, by default).
- **Electrolytes:** log sodium, potassium and magnesium with a time, using sea salt quick-add buttons (pinch, ¼ tsp, ½ tsp) or your own amounts. Set daily targets from your doctor to fill the progress bars.
- **Daily supplements and teas:** a checklist (matcha with shiitake, magnesium glycinate, vitamin D3, iron and Yogi ginger tea) that records the time you took each one. Edit names and doses; magnesium you enter counts toward the magnesium bar.
- **Bathroom:** log each pee (with optional urine colour, a hydration sign) and bowel movement with a time.
- **Feelings:** timed check-ins with a rating (Rough to Great), symptoms and notes. Warning signs such as dizziness, a racing heart or confusion show an alert.
- **Calorie target:** add your height, age and activity in Settings; the target (maintenance minus 500 kcal, never below 1,200) recalculates from your latest weigh-in and switches to maintenance once you reach your goal weight, every weekly-plan meal shows a calorie estimate (editable) and its protein (about 100 g or more a day), and an "Eaten today" bar adds up meals you mark as eaten plus anything extra you log.
- **Goal weight:** a progress bar fills as you approach your goal. A marker shows where an even pace would put you today.
- **After-fast meal plan:** three refeeding stages (days 1–3, 4–7, 8–14), then a Monday-to-Sunday weekly plan. Every day starts with ceremonial matcha and shiitake and ends with Yogi ginger tea; jollof and pasta each appear once a week. You can edit every meal and mark meals as eaten. Take it to your doctor before you use it.
- **Grocery list:** items grouped by category; tick what needs replacing, filter to only what you need, and clear the ticks after shopping.
- **Phone reminders:** `reminders.ics` adds 11 daily reminders (water, sea salt, supplements, weigh-in, check-in) to your phone's calendar for the 60 days.
- **Overview:** totals, a weight-and-water chart, a 60-day calendar, a daily log and a Copy as CSV button.

Set your start date, units and daily water goal in **Settings** at the bottom of the page.

## Where your data is saved

Your log is saved in your browser's local storage. It stays on that one device and browser, and clearing your browser data erases it. Use **Copy as CSV** to keep a backup.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute the tracker is live at `https://<your-username>.github.io/<repository-name>/`.

## Safety

A fast longer than a few days is safest with a doctor who can check your electrolytes and plan how to bring food back slowly. Stop and get urgent help for fainting, chest pain, a racing or irregular heartbeat, confusion or severe weakness.
