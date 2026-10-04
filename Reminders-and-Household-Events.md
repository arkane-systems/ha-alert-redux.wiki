# Reminders and Household Events

Not everything an alert says is a problem. Bins to put out, a parcel on the porch,
someone at the door, a tablet to take, a mode that's switched on. Recipes run from
simple to advanced; ● marks are explained on the [Home](Home#how-the-recipes-work)
page. Entity IDs are examples: change them to yours.

- [Garbage day](#garbage-day) ●
- [Package delivered](#package-delivered) ●
- [Doorbell while you're out](#doorbell-while-youre-out) ●●
- [Medication not taken](#medication-not-taken) ●●
- [Vacation mode on](#vacation-mode-on) ●●

---

## Garbage day

● Basic · **Manual** (or **Trigger**) · fired the evening before, dismissed when done

*From a real home: this is one of the author's own alerts.*

**The problem.** The garbage is collected tomorrow morning, and the dumpster needs
to be at the kerb tonight.

**Why this kind.** The schedule comes from somewhere else: a waste collection
integration, or a calendar. An automation **fires** a **Manual** alert the evening
before. It's **dismissable from the card**, so whoever takes the dumpster out
dismisses it ("done"), which is different from acknowledging it ("I know, I'll do it
later"). **Informational** priority: it's a reminder, not a problem.

**In the UI** (Add alert → Manual):

| Field | Value |
|---|---|
| Name | `Garbage Day` |
| Priority | Informational |
| Icon | `mdi:trash-can` |
| Dismissable from the card | On |
| Subject entity | `sensor.waste_collection_garbage` |
| *Notifications* → On message | `Garbage will be picked up tomorrow. Please take the dumpster to the kerb.` |
| *Notifications* → Done message | `Thank you.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Garbage Day
    kind: manual
    priority: informational
    icon: mdi:trash-can
    user_dismissable: true
    subject_entity: sensor.waste_collection_garbage
    message: Garbage will be picked up tomorrow. Please take the dumpster to the kerb.
    reminder_message: Garbage will be picked up tomorrow. Please take the dumpster to the kerb.
    done_message: Thank you.
```

**The automation**, assuming a sensor whose state is the number of days until the
next collection (adjust the condition to what yours reports):

```yaml
alias: Garbage day tomorrow
triggers:
  - trigger: time
    at: "18:00:00"
conditions:
  - condition: template
    value_template: "{{ states('sensor.waste_collection_garbage') | int(-1) == 1 }}"
actions:
  - action: alert_redux.fire
    target:
      entity_id: alert_redux.garbage_day
```

**What you'll see.** At six in the evening, an Informational alert, with reminders
until someone dismisses it. Informational is below the quiet-hours threshold, so a
loud group would hold it overnight.

**Variation: from a calendar, ending by itself.** If collections are on a calendar,
a **Trigger** alert can do the whole job with a *calendar* trigger, 12 hours before
each collection event, lasting 12 hours (so it ends at collection time, done or not).
It can't be dismissed (only manual alerts can), but it can be acknowledged.

```yaml
format: alert_redux
version: 1
alerts:
  - name: Recycling Tomorrow
    kind: trigger
    priority: informational
    icon: mdi:recycle
    triggers:
      - trigger: calendar
        event: start
        entity_id: calendar.waste_collection
        offset: "-12:00:00"
    condition: "{{ 'Recycling' in trigger.calendar_event.summary }}"
    duration: "12:00:00"
    message: Recycling goes out tonight.
```

---

## Package delivered

● Basic · **Manual** · ends by itself, data from the automation

**The problem.** A parcel was left on the porch. You want to know, and the reminder
should go away by itself after a few hours (it's been taken in, or it's too late
anyway).

**Why this kind.** A **Manual** alert with **End by itself after** 4 hours. The
automation that detects the parcel (a doorbell camera's package detection, a
delivery integration, a weight sensor) **fires** it with some **data**, which the
message uses as `fire_data`. Firing it again while it's up (a second parcel) restarts
the 4 hours and counts it.

**In the UI** (Add alert → Manual):

| Field | Value |
|---|---|
| Name | `Package Delivered` |
| Priority | Informational |
| Icon | `mdi:package-variant-closed` |
| Dismissable from the card | On |
| End by itself after | On |
| Duration | 4 hours |
| *Notifications* → On message | `A parcel was left at the {{ (fire_data or {}).get('location', 'door') }}.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Package Delivered
    kind: manual
    priority: informational
    icon: mdi:package-variant-closed
    user_dismissable: true
    ends_by_itself: true
    duration: "04:00:00"
    message: A parcel was left at the {{ (fire_data or {}).get('location', 'door') }}.
```

**The automation:**

```yaml
alias: Parcel on the porch
triggers:
  - trigger: state
    entity_id: binary_sensor.porch_camera_package_detected
    to: "on"
actions:
  - action: alert_redux.fire
    target:
      entity_id: alert_redux.package_delivered
    data:
      data:
        location: porch
```

(The outer `data` is the action's; the inner `data` is what the alert keeps as
`fire_data`.)

**What you'll see.** "A parcel was left at the porch.", and on the card a bar that
drains over the 4 hours. A second parcel sends the message again (unless you've
acknowledged it) and restarts the bar. **Dismiss** on the card when you've brought it
in.

![Package Delivered on the card, with its duration bar](images/package.png)

**Variations.**
- With a reminder schedule shorter than the duration, it reminds too; by default
  (10 minutes first), it would remind at 10, 30, 60 minutes and so on until it ends.
  For a quieter parcel, set **Reminder schedule** to empty.
- The data can be anything an automation knows: the carrier from a delivery
  integration, a photo URL, the time.

---

## Doorbell while you're out

●● Intermediate · **Trigger** · an event entity, the time of the ring

**The problem.** Someone rang the doorbell while nobody was home. The video doorbell
app notifies too, but you want it with your other alerts, on the card when you get
home, and only when it matters (you were out).

**Why this kind.** A ring is a moment: a **Trigger** alert. Modern doorbells are
*event* entities, whose state is the time of the last press, so the trigger is any
state change, except to or from `unavailable` (which isn't a ring). The
**condition** checks that nobody was home. A **duration** of an hour keeps it on the
card for when you're back.

**In the UI** (Add alert → Trigger):

| Field | Value |
|---|---|
| Name | `Doorbell While Out` |
| Priority | Notice |
| Icon | `mdi:doorbell` |
| Triggers | a State trigger on `event.front_doorbell`, not from `unavailable` or `unknown` |
| Condition | `{{ states('zone.home') \| int(0) == 0 }}` |
| Duration | 1 hour |
| *Notifications* → On message | `Someone rang the doorbell at {{ as_timestamp(trigger.to_state.last_changed) \| timestamp_custom('%H:%M') }}.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Doorbell While Out
    kind: trigger
    priority: notice
    icon: mdi:doorbell
    triggers:
      - trigger: state
        entity_id: event.front_doorbell
        not_from: [unavailable, unknown]
    condition: "{{ states('zone.home') | int(0) == 0 }}"
    duration: "01:00:00"
    message: >-
      Someone rang the doorbell at
      {{ as_timestamp(trigger.to_state.last_changed) | timestamp_custom('%H:%M') }}.
```

The time comes from the trigger, not from `now()`: messages on the card are kept up
to date as things change, and a message using `now()` would change every minute.

**What you'll see.** A Notice when the bell rings with the house empty; each further
ring restarts the hour and sends the message again (with the new time), unless
you've acknowledged it.

**Variations.**
- **A snapshot in the notification:** make a notifier group for it, say *Phone with
  camera*, with your phone's mobile app action and **Data**
  `image: /api/camera_proxy/camera.front_door`, and choose that group for this alert.
  The data belongs to the group, which is why a separate group is the way to do it.
- A doorbell that's a `binary_sensor`: the State trigger's **To** `on`.

---

## Medication not taken

●● Intermediate · **State** · not acknowledgeable, a button that resolves it

**The problem.** A daily tablet, to be taken by 9 a.m. If it hasn't been, a reminder
every half hour until it has. And no "acknowledge" to tap it away with: the only way
to make it stop is to take the tablet (and say so).

**Why this kind.** A toggle helper, `input_boolean.medication_taken`, says whether
today's dose has been taken; an automation turns it off at midnight. A **State**
alert fires while it's `off`, with an **Extra condition** that it's after 9 a.m.
**Acknowledgeable** off removes Acknowledge and Snooze everywhere. A **Taken** button
turns the helper on, which ends the alert.

**In the UI** (Add alert → State):

| Field | Value |
|---|---|
| Name | `Medication Not Taken` |
| Priority | Warning |
| Icon | `mdi:pill` |
| Entity / State | `input_boolean.medication_taken` / `off` |
| Extra condition | `{{ now().hour >= 9 }}` |
| Acknowledgeable | Off |
| *Notifications* → Notifier groups | *Phone* (Use the default notifier groups off) |
| *Notifications* → Reminder schedule | `30` (Use the default reminder schedule off) |
| *Notifications* → On message | `Time for your tablet.` |
| *Notifications* → Notification buttons | `Taken`: `input_boolean.turn_on` on `input_boolean.medication_taken` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Medication Not Taken
    kind: state
    priority: warning
    icon: mdi:pill
    acknowledgeable: false
    entity_id: input_boolean.medication_taken
    target_state: "off"
    condition: "{{ now().hour >= 9 }}"
    notifier_groups: [Phone]
    reminder_schedule: [30]
    message: Time for your tablet.
    buttons:
      - label: Taken
        action:
          - action: input_boolean.turn_on
            target:
              entity_id: input_boolean.medication_taken
```

**The reset automation:**

```yaml
alias: Reset medication
triggers:
  - trigger: time
    at: "00:00:00"
actions:
  - action: input_boolean.turn_off
    target:
      entity_id: input_boolean.medication_taken
```

**What you'll see.** At 9 a.m., if the helper is still off, "Time for your tablet."
with a single **Taken** button, and the same every 30 minutes. On the card, just the
**Taken** button. Pressing it (on the phone or the card) ends the alert for the day.
Taking it early (pressing **Taken** on a dashboard toggle before 9) means it never
fires.

**Variations.**
- A pill dispenser or a smart pill bottle can turn the helper on by itself.
- Twice a day: two helpers and two alerts, or a counter and a **Threshold**.
- Escalate to a family member if it's still not taken by noon: an
  [Alert state](Leaks-and-Climate#leak-not-acknowledged) alert, watching for
  `active` for 3 hours, to their phone.

---

## Vacation mode on

●● Intermediate · **State** · a status banner, not a notification

**The problem.** The house is in vacation mode (lights on a random schedule, the
heating set back, deliveries paused), and anyone looking at the hall tablet should
see that at a glance. Nobody needs a notification about it.

**Why this kind.** A **State** alert on the mode's helper. **Informational**,
**Acknowledgeable** off (there's nothing to acknowledge: it's a status, not news),
and **no notifier groups** and **no reminders**, so it only shows on the card, for as
long as the mode is on.

**In the UI** (Add alert → State):

| Field | Value |
|---|---|
| Name | `Vacation Mode On` |
| Priority | Informational |
| Icon | `mdi:airplane` |
| Entity / State | `input_boolean.vacation_mode` / `on` |
| Acknowledgeable | Off |
| *Notifications* → Use the default notifier groups | Off, with no groups chosen |
| *Notifications* → Use the default reminder schedule | Off, with the schedule empty |
| *Notifications* → On message | `Vacation mode is on: lights are on a schedule and the heating is set back.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Vacation Mode On
    kind: state
    priority: informational
    icon: mdi:airplane
    acknowledgeable: false
    entity_id: input_boolean.vacation_mode
    target_state: "on"
    notifier_groups: []
    reminder_schedule: []
    message: "Vacation mode is on: lights are on a schedule and the heating is set back."
```

**What you'll see.** A quiet blue box at the bottom of the card while the mode is on;
nothing anywhere else.

**Variations.**
- Guest mode, a cleaner visiting, the alarm in test mode, a "do not disturb" for a
  room.
- **One thing to know:** an unacknowledgeable alert always counts as unacknowledged,
  so the [summary sensors](Building-on-Alert-Redux#a-signal-light) will count it in
  `sensor.alert_redux_active`, and a signal light following the highest
  unacknowledged priority would stay at Informational for the whole holiday. If that
  matters, have the light ignore Informational.
- Whole groups of alerts *off* while you're away (the garden, the guest room):
  [Taking Alerts Out of Service](Taking-Alerts-Out-of-Service).
