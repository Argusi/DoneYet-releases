# Changelog

## [Unreleased]

## [1.5.0] - 2026-12-19

### Added
- **Reminder sound** and **Alarm sound** in Settings. Each opens the phone's sound picker, with a preview,
  Default and Silent. The new sound applies from the next alert; vibration and Do Not Disturb settings carry over.

## [1.4.0] - 2026-12-19

### Added
- **Alarm** or **Reminder** for each task, under "Alert type". An alarm rings at alarm volume, even on
  silent or vibrate, and keeps ringing until you tap **Done** or **Remind**. It wakes the screen and shows
  a full-screen alarm over the lock screen. On Android 14 and later, tap **Allow full-screen alarms** once.
  Reminder works as before and stays the default.
- Voice picks the type: "set an alarm for 6 am", "alarm to take my pills at 9 pm", "wake me up at 7" and
  "call the bank at 3 with an alarm" make an alarm; "remind me to…" makes a reminder.

## [1.3.0] - 2026-12-16

### Added
- New task by voice now sets the repeat as well: "every day", "every other day", "every 3 days",
  "every Monday and Thursday", "on Tuesdays", "weekdays", "Monday to Friday", "every weekend",
  "every day except Sunday", "every week", "every other Monday", "fortnightly on Friday",
  "on the 15th of every month", "monthly", "every 8 hours" and "hourly". A weekly task starts on the
  nearest of its days still to come, today included. Repeats DoneYet can't hold ("every year",
  "every 3 months", "twice a day", "every 30 minutes", "the first Monday of every month", "until Friday")
  are left in the title as said, and the repeat stays Once for you to set.

## [1.2.1] - 2026-12-16

### Added
- **Never** under "If not done, remind again after": the reminder shows once with just **Done**, and
  swiping it away doesn't bring it back. The task stays under Due now on Home until you tick it off, and
  its next repeat still arrives as usual.

## [1.2.0] - 2026-12-16

### Added
- New task by voice: tap the mic above **New task** and say it, like "remind me to call mum tomorrow at 5".
  The form opens with the title, date and time filled in for you to check and save. It understands times
  like "5 p.m.", "15:00", "1500", "half past 4", "noon", "in 20 minutes", "this afternoon" and "tonight",
  and dates like "tomorrow", "Friday", "the 1st" and "3rd of January". "Remind me to" is left out of the
  title. Repeats are set on the form: "every Monday" starts the task next Monday, and you pick the repeat.

## [1.1.0] - 2026-12-16

### Changed
- New look: DoneYet green colours, each task shows its time on the left, a summary line under the title,
  grouped settings and a **New task** button.
- Colour themes: Green, Teal, Blue, Slate, Purple, Rose, Orange, or your wallpaper colours (**Settings →
  Appearance → Colour**). Green is the default.

## [1.0.1] - 2026-12-16

### Added
- Update check: DoneYet looks for a new version once a day and tells you with a notification. **Settings →
  Updates** has **Check for updates**, and **Update** downloads the new version in your browser.

## [1.0.0] - 2026-12-16

First public release.

- Reminders stay in your notifications until you tap **Done**; **Remind** or swiping away brings them back
  after the task's remind interval.
- Repeats: daily, chosen days of the week, every N days or hours, monthly.
- A repeat that arrives while the last one is still not done shows as **Overdue** in the same notification.
- Alarms and not-done reminders come back after a reboot, clock or time-zone change.
- Health Check for notification and battery settings, with help for Samsung's sleeping apps.
- Optional descriptions under each task on the Home list.
