# Milestones

Ages, birthdays and anniversaries for your family — as of today or any date you pick.

- People and anniversaries grouped by family, each family with its own color
- Groups that span families (for example, everyone with one surname)
- Upcoming list for the next 12 months, with big milestones called out (round birthdays, 25th/50th anniversaries and so on)
- "Would be" ages for people who have passed, and notes on everyone
- Age calculator for any date
- Save and load a JSON backup

## Your data stays on your device

This repo holds only the app. It starts empty: the first time you open it, load your JSON backup (or add people with **+**). Everything you enter is saved in your browser on that device only — nothing is sent anywhere or committed here. `.gitignore` blocks backup files so they can't be pushed by accident.

To move your list between devices, use **Calculator → Backup → Save JSON file**, then **Load JSON file** on the other device.

## Use it on iPhone

Open the GitHub Pages link in Safari, tap **Share → Add to Home Screen**. It opens full-screen with its own icon.

Single file: `index.html`, no build step.
