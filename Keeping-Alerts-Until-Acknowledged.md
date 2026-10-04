# Keeping Alerts Until Acknowledged

Most alerts are about *now*: when the door closes, the garage alert has nothing more
to say. But some matter even if they stopped before anyone saw them. The freezer was
warm for twenty minutes at 3 a.m. A leak sensor tripped three times overnight and is
dry now. The power was off for an hour while you were out. If those alerts simply
end, there's no trace of them on the card in the morning.

Turn on **Keep until acknowledged** (`latching`) for those.

## What it does

When an alert that's kept until acknowledged stops firing **without having been
acknowledged**, it doesn't go back to `idle`: it's **`latched`**.

- It stays **on the card**, with a dashed border, saying when it stopped and how many
  times it fired, with **Acknowledge** and **Snooze**.
- It **keeps reminding** on its schedule (counted from when it first fired), and the
  default reminder says how long ago it stopped: "Freezer Too Warm stopped firing 2
  hours ago and hasn't been acknowledged."
- Its **done notification** (when it stops) says so too: the default adds "It's kept
  until acknowledged.", keeps the Acknowledge and Snooze buttons, and isn't cleared
  as final. In your own messages, the `latched` variable is true for these, and
  `duration` in a latched reminder is how long ago it stopped.
- **Acknowledging** it (by any route: card, phone, voice, a proxy switch, an
  automation) releases it to `idle`.
- **Snoozing** it puts its reminders off; it stays latched.
- If it **fires again** while latched, it's the same alert, active again, with its on
  notification, and its count carries on ("fired 3×").
- It counts as **unacknowledged** in the summary sensors, so a signal light stays on,
  and `sensor.alert_redux_latched` lists the latched alerts.

A firing that *was* acknowledged (or snoozed) before it ended ends as usual: someone
has seen it.

![A latched alert on the card](images/freezer-latched.png)

## When to use it

Use it when **the fact that it happened** needs attention, even after it's over:

| Alert | Why keep it |
|---|---|
| [Freezer too warm](Leaks-and-Climate#freezer-warm-overnight) | The food may need checking. |
| [Water leak](#a-leak-that-dried) | Something leaked; find out why. |
| [Power cut](Devices-and-Infrastructure#power-cut) | Fridges, freezers, and clocks. |
| [Motion while away](Security-and-Doors#motion-while-away) | Someone may have been in the house. |
| [Backup failed](Devices-and-Infrastructure#backup-failed) | The next one may fail too. |
| [Smoke detected](Leaks-and-Climate#smoke-detected) (its companion) | Check the house. |

Don't use it when the alert is only about the present: a door that *was* open and
now isn't, a bathroom that *was* humid. Latching those just leaves clutter to clear.

It needs the alert to be **acknowledgeable**: an alert nobody can acknowledge could
never be released. For an unacknowledgeable alert, use a latching **companion**, as
in [Smoke detected](Leaks-and-Climate#smoke-detected).

## A leak that dried

A leak sensor under the dishwasher trips during the night: a few drops each time it
runs a cycle, dry again within minutes. Without latching, three brief alerts at
2 a.m., each ending on its own, and nothing in the morning. With latching, one alert
that fired 3× and is waiting for you, plus an escalation that carries on as long as
it's unacknowledged, firing or not.

```yaml
format: alert_redux
version: 1
alerts:
  - name: Dishwasher Leak
    kind: state
    priority: critical
    icon: mdi:pipe-leak
    latching: true
    entity_id: binary_sensor.dishwasher_leak
    target_state: "on"
    notifier_groups: [Phone, Persistent]
    message: Water detected under the dishwasher.
  - name: Dishwasher Leak Unacknowledged
    kind: alert_state
    priority: emergency
    icon: mdi:pipe-leak
    alert: alert_redux.dishwasher_leak
    alert_states: [active, latched]
    delay_on: "00:30:00"
    notifier_groups: [Phone, Speakers]
    message: The dishwasher leak alert has not been acknowledged for 30 minutes.
```

The escalation watches `active` *and* `latched`: half an hour after the first drip,
it fires whether or not the sensor is still wet, and ends when someone acknowledges
*Dishwasher Leak*. (Being Emergency, and to the Speakers, it gets through quiet
hours: decide whether a drip at 2 a.m. deserves that. If not, make it Warning or
Notice, and the Speakers will hold it until morning.)

## Manual alerts

A manual alert that's dismissed latches only when **no person** dismissed it. A
person dismissing it from the card has seen it, so it ends as usual. An automation
dismissing it hasn't, so if it's kept until acknowledged, it latches. That makes "an
automation raised it, an automation cleared it, but nobody saw it" a latched alert.

## Clearing a latch without acknowledging

- **Disabling** the alert clears the latch (an admin action; useful when a sensor
  was faulty and the whole thing was nonsense).
- **Turning Keep until acknowledged off** releases it, without recording an
  acknowledgement.

## Coming from Alert2

Alert2's `ack_required` is the same idea; the Alert2 converter turns it into Keep
until acknowledged. See [Migrating from alert and Alert2](Migrating-from-alert-and-Alert2).
