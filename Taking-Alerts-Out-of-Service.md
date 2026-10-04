# Taking Alerts Out of Service

Sometimes an alert is right, but you don't want to hear it: you know the door is
open, you're cleaning the windows, the garden sensors are packed away for the
winter. Alert Redux has four ways to quieten an alert, from the lightest to the
heaviest.

| | Who | The alert… | Ends when |
|---|---|---|---|
| **Acknowledge** | anyone | keeps firing, without reminders | it stops firing (or someone unacknowledges it) |
| **Snooze** | anyone | is acknowledged for a while | the time is up (then it's active again, and reminds) |
| **Suspend** | admins | is disabled for a while: it ignores its inputs | the time is up |
| **Disable** | admins | is disabled until enabled | someone enables it |

## Acknowledging and snoozing

**Acknowledge** says "I know". The alert stays firing (and on the card, toned down),
but sends no more reminders, and its phone notifications are cleared. It's done
from the card, a notification's **Acknowledge** button, a voice command, or the
`alert_redux.ack` action. A new firing starts unacknowledged again.

**Snooze** says "I know, remind me later". It acknowledges the alert *until* a time.
If it's still firing then, it's active again, and a reminder goes out at once
(unless a scheduled one is due within 5 minutes). From:

- **the card**: the snooze menu, whose durations are set by the card's
  `snooze_durations` option (in minutes, default 15, 30, 60, 120, 240); a snoozed
  alert shows how long is left, and its menu can also keep it acknowledged or
  unsnooze it;
- **the phone**: the **Snooze Alert** button, for the alert's *Snooze button
  duration* (1 hour by default);
- **voice**: "snooze the garage door for 30 minutes";
- **an automation**: `alert_redux.snooze` with a `duration`.

Alerts that aren't **acknowledgeable** can be neither acknowledged nor snoozed.

## Suspending and disabling

**Disable** turns an alert off: its state is `disabled`, and it ignores its inputs
entirely. A firing alert stops (its done message says it was disabled, not
resolved). **Enabling** it starts from scratch: a condition alert waits for its data
and evaluates as if new, *delay before firing* and all.

**Suspend** is disabling with an end: for a duration, or until a date and time.
Then it enables itself.

Both are for **admins**: from the admin card's row buttons (suspend for an hour up to
a week, or until a date and time), or the `alert_redux.disable`,
`alert_redux.enable`, and `alert_redux.suspend` actions. Automations and scripts can
call them too. Disabled alerts aren't shown on the main card, only counted ("2
alerts disabled"); `sensor.alert_redux_disabled` lists them.

Snoozes and suspensions survive a restart.

## Recipes

### Cleaning the windows

While the windows are being cleaned, they'll be open for an hour, and every window
alert will fire. A script, on a dashboard button, suspends every alert with the
label *Windows* for an hour:

```yaml
alias: Cleaning windows
sequence:
  - action: alert_redux.suspend
    target:
      label_id: windows
    data:
      duration: "01:00:00"
```

All the Alert Redux actions take a normal **target**: entity IDs, areas, floors,
devices, or labels. That's what makes labels so useful for alerts.

### The garden over winter

The pond pump, the greenhouse heater, and the irrigation have alerts that are
pointless from November to March. Disable them all on 1 November and enable them on
1 March, with two automations:

```yaml
alias: Garden alerts off for winter
triggers:
  - trigger: template
    value_template: "{{ now().month == 11 and now().day == 1 }}"
actions:
  - action: alert_redux.disable
    target:
      label_id: garden
```

```yaml
alias: Garden alerts on for spring
triggers:
  - trigger: template
    value_template: "{{ now().month == 3 and now().day == 1 }}"
actions:
  - action: alert_redux.enable
    target:
      label_id: garden
```

Or, simpler, suspend them in November `until` a date in March, once a year.

### Away on holiday

Alerts about things that only matter when you're home (the laundry, the dishwasher,
a window open with the heating on) can be suspended until you're back:

```yaml
action: alert_redux.suspend
target:
  label_id: household
data:
  until: "2026-12-28 18:00:00"
```

Times without a time zone are local. A time in the past is refused.

And for the opposite (alerts that matter *more* while you're away), see
[Motion while away](Security-and-Doors#motion-while-away) and
[Vacation mode on](Reminders-and-Household-Events#vacation-mode-on).

### A sensor you're replacing

When a sensor is being replaced, its alert would show *no data* (or fire, for an
"offline" alert). Suspend it from the admin card for a day. When the new sensor has
the same entity ID, the alert just carries on; if it doesn't, edit the alert to use
the new one.

### Doing it by voice, or from Alexa

"Snooze the server room for an hour" works through Assist; Alexa and Google Home can
press an alert's **snooze button** proxy. See [Voice Control](Voice-Control).

## Which to use

- **"I know, I'm dealing with it"**: acknowledge.
- **"I know, but tell me again if it's still going later"**: snooze.
- **"This will be wrong for a while, and I know why"**: suspend.
- **"This alert is broken or doesn't apply right now"**: disable (and fix it, or
  delete it).
