# Appliances and Chores

Machines that have finished, machines that have been left on, machines that aren't
working properly, and the maintenance nobody remembers. Recipes run from simple to
advanced; ● marks are explained on the [Home](Home#how-the-recipes-work) page.
Entity IDs are examples: change them to yours.

- [Clean laundry ready](#clean-laundry-ready) ●
- [Dishwasher needs emptying](#dishwasher-needs-emptying) ●●
- [Craft room hotplate left on](#craft-room-hotplate-left-on) ●●
- [Car charging interrupted](#car-charging-interrupted) ●●
- [Pool pump power low](#pool-pump-power-low) ●●
- [Filter change due](#filter-change-due) ●●●

---

## Clean laundry ready

● Basic · **Manual** · fired and dismissed by automations, dismissable from the card

*From a real home: this is one of the author's own alerts.*

**The problem.** The washing machine finished an hour ago, and the wet laundry is
still sitting in it.

**Why this kind.** Knowing the wash has *finished* takes some logic (power use, or
the machine's own status), and you may already have an automation or a template
binary sensor that knows. So the alert is **Manual**: an automation **fires** it
when the wash finishes, and **dismisses** it when the door is opened. It's also
**dismissable from the card**, for when you emptied it and the door sensor didn't
notice.

Note the difference between *acknowledging* and *dismissing*. Acknowledging says "I
know": the alert stays on the card, quietly, without reminders. Dismissing says
"it's done": the alert ends.

**In the UI** (Add alert → Manual):

| Field | Value |
|---|---|
| Name | `Clean Laundry Ready` |
| Priority | Notice |
| Icon | `mdi:washing-machine` |
| Dismissable from the card | On |
| Subject entity | `binary_sensor.washing_machine_running` |
| *Notifications* → On message | `Clean laundry is ready in the washing machine.` |
| *Notifications* → Reminder message | `Clean laundry has been ready in the washing machine for {{ duration }}.` |
| *Notifications* → Done message | `The washing machine has been emptied.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Clean Laundry Ready
    kind: manual
    priority: notice
    icon: mdi:washing-machine
    user_dismissable: true
    subject_entity: binary_sensor.washing_machine_running
    message: Clean laundry is ready in the washing machine.
    reminder_message: Clean laundry has been ready in the washing machine for {{ duration }}.
    done_message: The washing machine has been emptied.
```

**The automations** (Settings → Automations → Create → Edit in YAML):

```yaml
alias: Laundry finished
triggers:
  - trigger: state
    entity_id: binary_sensor.washing_machine_running
    from: "on"
    to: "off"
actions:
  - action: alert_redux.fire
    target:
      entity_id: alert_redux.clean_laundry_ready
```

```yaml
alias: Laundry collected
triggers:
  - trigger: state
    entity_id: binary_sensor.washing_machine_door
    to: "on"
actions:
  - action: alert_redux.dismiss
    target:
      entity_id: alert_redux.clean_laundry_ready
```

Dismissing an alert that isn't firing does nothing, so the second automation
doesn't need to check.

**What you'll see.** When the wash finishes, a Notice alert, with reminders at 10,
30, and 60 minutes, then hourly. On the card it has a **Dismiss** button as well as
Acknowledge and Snooze. Opening the washer door ends it, with "The washing machine
has been emptied."

![Clean Laundry Ready on the card, with its Dismiss button](images/laundry.png)

**Variations.**
- If the machine's integration has a "finished" state, an **On/off** alert can do
  the same without automations: the next recipe.
- Add a **Start dryer** button that runs your dryer's start action.
- Make reminders gentler for chores: a **Reminder schedule** of `30, 60`.

---

## Dishwasher needs emptying

●● Intermediate · **On/off** · triggers on both sides

**The problem.** The dishwasher finished this morning; nobody has emptied it, and
the dirty dishes are piling up next to it.

**Why this kind.** What starts it (the dishwasher *finishing*) and what ends it
(someone *opening the door*) are different things. A template can't express that:
"finished and the door hasn't been opened since" needs memory. An **On/off** alert
has separate **on** and **off** criteria, and each counts when it *happens*: the on
trigger turns it on, the off trigger turns it off. No helper, no automation.

**In the UI** (Add alert → On/off):

| Field | Value |
|---|---|
| Name | `Dishwasher Needs Emptying` |
| Priority | Informational |
| Icon | `mdi:dishwasher` |
| On triggers | a State trigger on `sensor.dishwasher_operation_state`, to `finished` |
| Off triggers | a State trigger on `binary_sensor.dishwasher_door`, to `on` |
| *Notifications* → On message | `The dishwasher is clean. Time to empty it.` |
| *Notifications* → Reminder schedule | `60` (Use the default reminder schedule off) |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Dishwasher Needs Emptying
    kind: on_off
    priority: informational
    icon: mdi:dishwasher
    on_triggers:
      - trigger: state
        entity_id: sensor.dishwasher_operation_state
        to: finished
    off_triggers:
      - trigger: state
        entity_id: binary_sensor.dishwasher_door
        to: "on"
    message: The dishwasher is clean. Time to empty it.
    reminder_schedule: [60]
```

**What you'll see.** An Informational alert when the cycle finishes, reminding
hourly. Informational is below the quiet-hours threshold, so a loud group wouldn't
announce it at night. Opening the door ends it.

**Variations.**
- Without a door sensor, make it **Manual** with **Dismissable from the card** on,
  fired by an automation, or put an **Emptied** button on it that runs a script.
- Each side can also be a **template**, or both a template and triggers ("a trigger
  fires while the template is true"). A side with a template can have a delay.
- On/off is also the kind for "on when the alarm goes off, off only when someone
  disarms it": an alert that the condition clearing doesn't end.

---

## Craft room hotplate left on

●● Intermediate · **State** · a long delay, a button that fixes it

*From a real home: this is one of the author's own alerts, on the hotplate in the
basement craft room where the dyeing, soap-making, and brewing happen.*

**The problem.** The hotplate is on a smart plug. Some jobs keep it on for an hour or
more, but nothing keeps it on for more than two; after that, it's been forgotten.

**Why this kind.** One switch, `on`: a **State** alert, with a **delay before
firing** of two hours. A **Turn off** button means you can deal with it from the
sofa, once you're sure it's safe to.

**In the UI** (Add alert → State):

| Field | Value |
|---|---|
| Name | `Craft Room Hotplate Left On` |
| Priority | Warning |
| Icon | `mdi:fire` |
| Entity / State | `switch.craft_room_hotplate` / `on` |
| Delay before firing | 2 hours |
| *Notifications* → On message | `The craft room hotplate has been on for over two hours.` |
| *Notifications* → Reminder message | `The craft room hotplate is still on (alert firing for {{ duration }}).` |
| *Notifications* → Done message | `The craft room hotplate is now off.` |
| *Notifications* → Notification buttons | `Turn off`: `switch.turn_off` on `switch.craft_room_hotplate` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Craft Room Hotplate Left On
    kind: state
    priority: warning
    icon: mdi:fire
    entity_id: switch.craft_room_hotplate
    target_state: "on"
    delay_on: "02:00:00"
    message: The craft room hotplate has been on for over two hours.
    reminder_message: The craft room hotplate is still on (alert firing for {{ duration }}).
    done_message: The craft room hotplate is now off.
    buttons:
      - label: Turn off
        action:
          - action: switch.turn_off
            target:
              entity_id: switch.craft_room_hotplate
```

**What you'll see.** Two hours after it's switched on, a Warning with a **Turn off**
button. `duration` in the reminder is how long the *alert* has been firing, not how
long the plate has been on: hence the wording.

**Variations.**
- "On, and nobody in the room": an **Extra condition**
  `{{ is_state('binary_sensor.craft_room_occupancy', 'off') }}` with a much shorter
  delay, say 15 minutes. Note that the delay counts from when *both* are true.
- An iron, a soldering station, a space heater: the same recipe, different times. For
  many of them, a [generator](Generators) over a label *heat source*.

---

## Car charging interrupted

●● Intermediate · **On/off** · a template on side with a delay, triggers off

**The problem.** The car is plugged in for the night, but charging stopped early: the
breaker tripped, or the charger faulted. You find out in the morning, with half a
battery.

**Why this kind.** Starting it needs a judgement: plugged in, *not* charging, and
below the charge limit, for five minutes. Ending it is simpler: charging resumes, or
the car is unplugged. That asymmetry suits **On/off**. There's a practical reason
too: many cars stop reporting when they go to sleep, and their battery sensor goes
unavailable. A Template alert would then have *no data*, and could end after its
grace period. An On/off alert that's firing only looks at its *off* side, so the
car sleeping doesn't matter.

**In the UI** (Add alert → On/off):

| Field | Value |
|---|---|
| Name | `Car Charging Interrupted` |
| Priority | Warning |
| Icon | `mdi:ev-station` |
| On template | `{{ is_state('binary_sensor.car_plugged_in', 'on') and is_state('binary_sensor.car_charging', 'off') and states('sensor.car_battery') \| float < states('number.car_charge_limit') \| float }}` |
| Delay before firing | 5 minutes |
| Off triggers | State triggers: `binary_sensor.car_charging` to `on`; `binary_sensor.car_plugged_in` to `off` |
| *Notifications* → On message | `The car stopped charging at {{ states('sensor.car_battery') }} %.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Car Charging Interrupted
    kind: on_off
    priority: warning
    icon: mdi:ev-station
    on_template: >-
      {{ is_state('binary_sensor.car_plugged_in', 'on')
         and is_state('binary_sensor.car_charging', 'off')
         and states('sensor.car_battery') | float
             < states('number.car_charge_limit') | float }}
    delay_on: "00:05:00"
    off_triggers:
      - trigger: state
        entity_id: binary_sensor.car_charging
        to: "on"
      - trigger: state
        entity_id: binary_sensor.car_plugged_in
        to: "off"
    message: The car stopped charging at {{ states('sensor.car_battery') }} %.
```

`| float` without a default is deliberate: if the battery level is unavailable, the
template fails, which counts as *no data*, not *false*.

**What you'll see.** If charging stops below the limit for five minutes, a Warning
(which gets through quiet hours, which is the point). It ends when charging restarts
or you unplug.

**Variations.**
- Charging that never *starts*: the same, with an **Extra condition** that it's after
  your off-peak start time.
- For a charging schedule that pauses deliberately, add the schedule to the on
  template.

---

## Pool pump power low

●● Intermediate · **Threshold** · a minimum, only while it should be running

*From a real home: this is one of the author's own alerts.*

**The problem.** The pool pump is switched on, but drawing much less power than it
should: it's lost its prime, or the basket is clogged. It's running dry, and will
burn out.

**Why this kind.** A value below a limit: **Threshold**, with a **Minimum** of 300 W.
But the pump is often off on purpose, and then its power is 0 W, which isn't a
problem. The **Extra condition** limits the alert to when the pump is switched on;
when it's switched off, the alert ends. A short **delay before firing** gives the
pump time to spin up.

**In the UI** (Add alert → Threshold):

| Field | Value |
|---|---|
| Name | `Pool Power Low` |
| Priority | Critical |
| Icon | `mdi:pool` |
| Value entity | `sensor.pool_pump_power` |
| Minimum | `300` |
| Extra condition | `{{ is_state('switch.pool_pump', 'on') }}` |
| Delay before firing | 30 seconds |
| *Notifications* → On message | `The pool pump may not be working properly. Please check it.` |
| *Notifications* → Reminder message | `The pool pump has not been working properly for {{ duration }}. Please check it.` |
| *Notifications* → Done message | `Pool pump operation normal.` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Pool Power Low
    kind: threshold
    priority: critical
    icon: mdi:pool
    entity_id: sensor.pool_pump_power
    minimum: "300"
    condition: "{{ is_state('switch.pool_pump', 'on') }}"
    delay_on: "00:00:30"
    message: The pool pump may not be working properly. Please check it.
    reminder_message: The pool pump has not been working properly for {{ duration }}. Please check it.
    done_message: Pool pump operation normal.
```

**What you'll see.** A Critical alert, but only while the pump is meant to be
running.

**Variations.**
- A **Turn off pump** button, to protect it until you can look.
- Too *much* power (a seized motor): a **Maximum** as well.
- Any appliance with a power-monitoring plug: freezers (power 0 W means it's off),
  sump pumps, aquarium filters.

---

## Filter change due

●●● Advanced · **Template** · a date, daily reminders, a button that resets it

**The problem.** The furnace filter should be changed every 90 days. Nobody remembers
when it was last done.

**Why this kind.** Keep the date of the last change in a **Date** helper
(`input_datetime.furnace_filter_changed`, date only). A **Template** alert fires
when it's more than 90 days ago. A **Filter changed** button sets the helper to
today, which ends the alert, and starts the next 90 days. **Informational**
priority, and a **reminder schedule** of `1440` (minutes: once a day): this is a
chore, not an emergency.

**In the UI** (Add alert → Template):

| Field | Value |
|---|---|
| Name | `Furnace Filter Due` |
| Priority | Informational |
| Icon | `mdi:air-filter` |
| Template | `{{ now().timestamp() - as_timestamp(states('input_datetime.furnace_filter_changed')) > 90 * 86400 }}` |
| *Notifications* → Reminder schedule | `1440` (Use the default reminder schedule off) |
| *Notifications* → On message | `The furnace filter was last changed on {{ states('input_datetime.furnace_filter_changed') }}. Time for a new one.` |
| *Notifications* → Notification buttons | `Filter changed`: `input_datetime.set_datetime` on `input_datetime.furnace_filter_changed`, with `date: "{{ now().date() }}"` |

**To import:**

```yaml
format: alert_redux
version: 1
alerts:
  - name: Furnace Filter Due
    kind: template
    priority: informational
    icon: mdi:air-filter
    template: >-
      {{ now().timestamp()
         - as_timestamp(states('input_datetime.furnace_filter_changed'))
         > 90 * 86400 }}
    reminder_schedule: [1440]
    message: >-
      The furnace filter was last changed on
      {{ states('input_datetime.furnace_filter_changed') }}. Time for a new one.
    buttons:
      - label: Filter changed
        action:
          - action: input_datetime.set_datetime
            target:
              entity_id: input_datetime.furnace_filter_changed
            data:
              date: "{{ now().date() }}"
```

**What you'll see.** On the 91st day, an Informational alert with a **Filter
changed** button, on the card and the phone, and once a day after that. Press the
button when it's done, and it ends.

![Furnace Filter Due on the card, with its Filter changed button](images/filter-due.png)

**Variations.**
- Water softener salt, smoke alarm batteries, the car's MOT: the same recipe with
  other dates and intervals.
- Run-hours instead of days: a **Threshold** alert on a run-hours sensor (a
  `history_stats` sensor of the furnace running), with a **Maximum** from an
  `input_number`, and a button that resets it.
- Snoozing it from the card for a few days: the card's snooze menu is set by its
  `snooze_durations` option, in minutes (`[1440, 4320]` for one and three days).
