# Escalation and Supersession

One situation often deserves more than one alert: a door that's *open*, then *left
open*; a room that's *warm*, then *hot*, then *dangerously hot*; a leak that's been
*ignored*. Alert Redux has two tools for this:

- **Supersession**: one alert silences others while it's firing, so you hear about
  each situation once, at its most serious.
- **Escalation**: an **Alert state** alert watches another alert, and speaks up when
  that one has been in some state (usually unacknowledged) for too long.

## How supersession works

In an alert's **Supersession** section, list the alerts it **supersedes**. Then,
while it's firing:

- The alerts it supersedes send **no on and no reminder notifications**. Their own
  state is unaffected: they still fire, and can still be acknowledged.
- On the card, they **fold under** it, with a count; click to show them.
- Supersession is **transitive**: if A supersedes B and B supersedes C, A supersedes
  C. Cycles are refused.
- If a superseded alert starts firing at the same moment as its superseder (within
  the **debounce**, half a second), its on notification is never sent.
- If both stop together (within the **done window**, 5 seconds), only the
  superseder's done notification is sent.

Each relationship can also **propagate** acknowledgements from the superseded alert
to the superseding one (*When it's acknowledged*):

| Propagation | Acknowledging the superseded alert… |
|---|---|
| *Do nothing to this alert* (the default) | …does just that. |
| *Acknowledge this alert* | …acknowledges the superseding alert too. If that isn't firing yet, it's **pre-acknowledged**: when it fires, it starts acknowledged, as long as the superseded alert is still acknowledged. |
| *Snooze this alert* | …snoozes the superseding alert for the given time, or **pre-snoozes** it if it isn't firing yet. |

Pre-acknowledgements show in the superseding alert's `pre_acked_by` and
`pre_snoozed_until` attributes.

## Pattern: open, then left open

The commonest use, as a full recipe:
[Door open, then left open](Security-and-Doors#door-open-then-left-open). In
short: *Open* (no delay) and *Left Open* (a delay), the second superseding the
first, with propagation so that acknowledging *Open* covers *Left Open* (fully, or
for a few hours).

A timeline, with propagation *Snooze* for 4 hours:

```mermaid
sequenceDiagram
    participant D as Door
    participant O as Door Open
    participant L as Door Left Open
    participant P as Your phone
    D->>O: opens (0:00)
    O->>P: "The door is open."
    P->>O: Acknowledge (0:02)
    O-->>L: pre-snoozed until 4:02
    D->>L: still open (0:10)
    Note over L: fires already snoozed: silent
    Note over L: 4:02: snooze ends, still open
    L->>P: reminder: "The door has been left open."
```

The same thing for every door, with generators:
[Generators](Generators#door-open-and-left-open-for-every-door).

## Pattern: a chain of thresholds

The server room has three levels of trouble, each more urgent, each to more people.
Three **Threshold** alerts on the same sensor, each superseding the one below. While
*Critical Heat* is firing, *Hot* and *Warm* are silent and folded under it; as the
room cools, *Critical Heat* ends, and *Hot* is visible again (and reminds, if
unacknowledged).

| Alert | Maximum | Priority | Groups | Supersedes |
|---|---|---|---|---|
| Server Room Warm | 75 °F | Notice | defaults | |
| Server Room Hot | 80 °F | Warning | defaults | *Warm* |
| Server Room Critical Heat | 90 °F | Emergency | Phone, Speakers, Persistent | *Hot* (and so *Warm*) |

```yaml
format: alert_redux
version: 1
alerts:
  - name: Server Room Warm
    kind: threshold
    priority: notice
    icon: mdi:thermometer
    entity_id: sensor.server_room_temperature
    maximum: "75"
    hysteresis: 1
    message: The server room is warm ({{ states('sensor.server_room_temperature') }} °F).
  - name: Server Room Hot
    kind: threshold
    priority: warning
    icon: mdi:thermometer-high
    entity_id: sensor.server_room_temperature
    maximum: "80"
    hysteresis: 1
    message: The server room is hot ({{ states('sensor.server_room_temperature') }} °F).
    supersedes:
      - alert: alert_redux.server_room_warm
  - name: Server Room Critical Heat
    kind: threshold
    priority: emergency
    icon: mdi:fire-alert
    entity_id: sensor.server_room_temperature
    maximum: "90"
    hysteresis: 2
    notifier_groups: [Phone, Speakers, Persistent]
    reminder_schedule: [2]
    message: >-
      The server room is at {{ states('sensor.server_room_temperature') }} °F.
      Shut down the servers!
    supersedes:
      - alert: alert_redux.server_room_hot
```

Only *Critical Heat* names *Hot*; supersession being transitive, it covers *Warm*
too. As the room heats up, each alert fires as it crosses its limit, and the lower
ones fall silent. You hear "warm", then "hot", then "critical": three on
notifications in all, and only the highest one's reminders.

Propagation is left at *Do nothing* here, deliberately: acknowledging "warm" ("I
know, I've opened the door") shouldn't stop you hearing about "critical".

![The chain on the card: Server Room Critical Heat, with Hot and Warm folded under it](images/server-chain.png)

## Pattern: escalate if nobody responds

An **Alert state** alert watching another alert for `active`, with **For how long**
set, fires when that alert has gone unacknowledged that long. It's a full alert, with
its own priority, groups, card entry, and history, and it ends by itself when the
original is acknowledged (or stops). Full recipe:
[Leak not acknowledged](Leaks-and-Climate#leak-not-acknowledged).

Some ways to use it:

- **Louder**: the original goes to phones; the escalation goes to the speakers.
- **Wider**: the original goes to the person on duty; the escalation goes to
  everyone, or a neighbour.
- **More urgent**: the escalation is Emergency, which on an iPhone sounds through
  silent mode.
- **Several steps**: an escalation of the escalation ("still nobody after an hour").

**Don't make the escalation supersede the alert it watches.** It's tempting (one
alert on the card instead of two), but the original would then fold under the
escalation, and someone acknowledging the *visible* alert (the escalation) wouldn't
be acknowledging the original. The escalation would keep firing, since the original
is still `active`. Leave them separate: acknowledging the original ends both.

**Latching alerts:** if the original is
[kept until acknowledged](Keeping-Alerts-Until-Acknowledged), watch `active` *and*
`latched`, so the escalation doesn't stop just because the condition did.

## Pattern: a companion that remembers

Supersession in the other direction: an alert that **can't** be acknowledged
(smoke, while there's smoke) superseding a latching companion that watches it. The
companion is silent while the main alert fires, and stays behind afterwards until
someone acknowledges it. Full recipe:
[Smoke detected](Leaks-and-Climate#smoke-detected).

## Things to know

- A superseded alert is hidden on the card and silent, so it doesn't count as
  unacknowledged in the summary sensors (`sensor.alert_redux_active`,
  `sensor.alert_redux_highest_unacked_priority`): acknowledging the alert you can see
  quiets a signal light. `sensor.alert_redux_superseded` lists what's left out.
- A **latched** alert isn't firing, so it supersedes nothing. A latched alert that a
  firing alert supersedes is hidden and silent, like a firing one.
- If a superseded alert's reminder falls due just as its superseder is about to fire
  (its delay is about to run out), the reminder waits, and is dropped if the
  superseder fires.
- The edit form of an alert lists the alerts that refer to it. Deleting an alert
  that others supersede leaves their references broken, with a Repairs issue; delete
  the referrers first.
- The debounce and done window are in the integration's options, under
  *Supersession*.
