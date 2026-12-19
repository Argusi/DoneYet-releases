<p align="center"><img src="docs/icon.png" width="96" alt=""></p>

# DoneYet

A tasks and reminders app for Android. A reminder stays in your notifications until you tap **Done**.
No accounts, no cloud, no history.

<p align="center">
  <img src="docs/screenshots/home.png" width="200" alt="Task list with two tasks due now and four upcoming">
  <img src="docs/screenshots/edit.png" width="200" alt="Editing a task: time, repeat and remind interval">
  <img src="docs/screenshots/home-dark.png" width="200" alt="Task list in dark mode with the purple theme">
  <img src="docs/screenshots/settings-dark.png" width="200" alt="Settings with the colour theme picker">
</p>

- At the task's time a notification appears with **Done** and **Remind in N min**.
- **Done** clears it and schedules the next repeat. A one-time task turns itself off.
- **Remind**, or swiping it away, hides it and brings it back after the task's remind interval. Set the
  interval to **Never** and it shows once with just **Done**; a swipe dismisses it for good.
- **Alarm or Reminder** per task: an alarm rings at alarm volume (even on silent) until you tap **Done** or
  **Remind**, and shows full screen over the lock screen. A reminder is a normal notification. Pick each
  type's sound in Settings.
- Repeats: daily, chosen days of the week, every N days or hours, monthly (the 29th–31st use the last day of
  shorter months).
- If the next repeat arrives while the last one is still not done, the same notification says **Overdue**
  (never a second copy).
- After a reboot, clock or time-zone change, alarms are set again and not-done reminders come back.
- Times are local: 09:00 daily stays 09:00 after travel or a daylight-saving change.
- **New task by voice**: tap the mic and say "remind me to call mum tomorrow at 5". The form opens with
  "Call mum", tomorrow, 17:00 filled in; check it and save. Hours without a.m./p.m. read 1–6 as afternoon and
  7–11 as morning; "morning", "afternoon", "evening" and "tonight" decide. Repeats are filled in too:
  "every day", "every other day", "every Monday and Thursday", "weekdays", "every day except Sunday",
  "fortnightly on Friday", "on the 15th of every month", "every 8 hours". Repeats DoneYet can't hold
  ("every year", "twice a day", "the first Monday of every month") stay in the title for you to set by hand.
  "Set an alarm for 6 am" or "wake me up at 7" makes an alarm; "remind me to…" makes a reminder.
- Follows light/dark mode. Pick a colour theme (green, teal, blue, slate, purple, rose, orange) or your wallpaper colours in Settings → Appearance.

Needs Android 10 or newer.

## Install

1. On the phone, open [Releases](https://github.com/Argusi/DoneYet-releases/releases/latest), download
   `DoneYet-x.y.z-android.apk` and open it. Android asks you to allow installing apps from your browser.
2. Open DoneYet and allow notifications.
3. If the red "settings need fixing" card shows, tap **Fix** and fix each red item in the Health Check
   (Battery: tap Fix, then **Allow**).
4. On Samsung phones, tap **Show me how** under "Samsung: Never sleeping apps" and follow the steps, so
   reminders arrive on time.

## Updates

DoneYet checks for a new version once a day and tells you with a notification. Tap it (or **Settings →
Updates → Update**) and your browser downloads the new version; open the download to install it over the old
one. Your tasks stay. Updates come from version 1.0.1 on; on 1.0.0, download new versions from
[Releases](https://github.com/Argusi/DoneYet-releases/releases/latest).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Argusi/DoneYet-releases/issues).

See [CHANGELOG.md](CHANGELOG.md) for what's new.

