# Zoe Planner

A phone-first planner web page for a busy high school senior: school, clubs,
tutoring, studying, social time, and personal time.

The whole planner is one file: **`Zoe-Planner.html`**. There is no app to
install, no build step, and no tools to download. To change the planner, edit
that one file.

## How it works

Built to be low-effort for an ADHD brain: one thing at a time, adding stuff in
one line, and a little reward for finishing.

- **Today:** a "Start here" card shows just *one* thing to do, with
  **Done**, **Just 10 min** (a focus timer), **Something else**, and
  **Move to tomorrow**. Below it: the day's schedule, the next few to-dos
  (the rest stay tucked away), and what's due soon. Unfinished to-dos from
  earlier days roll forward automatically instead of piling up.
- **Week:** a balance bar showing where the week's time goes by category, plus
  each day's events, to-dos, and due dates. Tap **+** on a day to add to it.
- **Due:** tests and assignments with a days-left countdown.
- **Settings** (gear icon): your name, the sky style, and backups.

**Quick add** (the bar at the bottom) understands plain phrases and shows what
it understood before you add it:

| Type this                 | You get                                  |
| ------------------------- | ---------------------------------------- |
| `bio test fri`            | A test due Friday                        |
| `english essay due mon`   | An assignment due Monday                 |
| `robotics 3-5pm`          | A Clubs event today, 3–5 PM              |
| `tutoring at 4 tomorrow`  | A Tutoring event tomorrow at 4 PM        |
| `call grandma tonight`    | A Social to-do for today                 |
| `read chapter 5`          | A School to-do for today                 |

The sliders icon opens the full form for anything quick add gets wrong.

The sky behind the planner follows the time of day (dawn, day, golden hour,
night) with the sun or moon moving across it. Settings can pin it to always day
or always night.

## Sending reminders (you add, she gets notified)

Open **`send.html`** on the planner link (e.g.
`https://<github-username>.github.io/<repo-name>/send.html`) and bookmark it.

1. The first time, fill in your name, her name, and her phone number. These are
   saved only on your phone. With a number, Messages opens straight to her.
2. Type what she needs to remember, the same way as quick add
   (`bio test mon`, `robotics tue 3:30-5pm`). Add one or several. Under each
   item you'll see when you'll be reminded to follow up.
3. Tap **Text it to Zoe**. Messages opens with the text ready. It has a link
   she taps once to add everything to her planner.
4. Tap **Add reminders to my Calendar**. Your Calendar now pings *you* at the
   right times:
   - Events: 1 hour before
   - Tests and due dates: 7 PM the night before (or 7 AM that day if it's sooner)
   - To-dos with a time: 30 minutes before
   - To-dos without a time: 8 AM that day
5. When a ping goes off, open it in Calendar and tap the link. A page opens with
   the follow-up text written ("Bio test is tomorrow. You've got this!"). Tap
   **Text Zoe** and send it.

She doesn't set anything up. She just gets texts from you. There's no server
or account: the reminders travel inside the links.

Turn off **Remind me to text Zoe** on the send page if you only want to send the
first text.

## Phone alerts on her own phone (optional)

If she'd rather get alerts straight from her own phone, the planner can put
her plans in her Calendar. **Settings → Phone alerts** (or the "Want your phone to remind
you?" banner) builds a calendar file with alerts:

- Events: 30 minutes before
- Tests and due dates: 7 PM the night before and 7 AM that day
- To-dos with a time: at that time
- Optional: to-dos without a time (8 AM), and a daily 7:30 AM nudge to open the planner

On iPhone, tap **Add All** when Calendar asks. If nothing pops up, open the
Files app → Downloads and tap the `.ics` file. Each time she adds more stuff,
**Add new things to Calendar** sends only the new items. Edits made after an
item is in Calendar need to be made in Calendar too.

## Where the data lives

Everything is saved **in the phone's browser** (`localStorage`). There is no
account, no server, and no database. Nothing is sent anywhere.

- Use the same browser each time (Safari on iPhone). Another browser, or
  Private Browsing, won't see the saved planner.
- Clearing the browser's website data erases the planner.
- Use **Settings → Save a backup file** regularly. The planner reminds you after
  7 days. **Restore from a backup** brings one back in.

## The link

The page is shared with a plain GitHub Pages link. It's just the file being
shown in a browser, with no app and no install.

**One-time setup:** in this repo, go to **Settings → Pages**. Under
**Build and deployment → Source**, choose **Deploy from a branch**, pick
**main** and **/ (root)**, then click **Save**. After a minute or two the link
appears at the top of that page:

`https://<github-username>.github.io/<repo-name>/`

That link opens `Zoe-Planner.html` (through `index.html`). Any change merged
into `main` shows up at the same link within a few minutes.

**On iPhone:** open the link in Safari. To get back to it quickly, bookmark it,
or use **Share → Add to Home Screen** as a shortcut.

## Files

| File               | What it is                                     |
| ------------------ | ---------------------------------------------- |
| `Zoe-Planner.html` | The entire planner: layout, styles, and code    |
| `index.html`       | Sends the main link to `Zoe-Planner.html`       |
| `send.html`        | Opens the "send a reminder" page               |
| `README.md`        | This guide                                     |

## Changing the look

All colors are CSS variables at the top of `Zoe-Planner.html`: `:root` for the
daytime look, and `[data-sky="dawn"]`, `[data-sky="golden"]`, `[data-sky="night"]`
for the other times of day.
