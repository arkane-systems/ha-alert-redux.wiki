# Reacting to Alerts

Notifier groups cover most of what an alert needs to say, and who to say it to.
Sometimes you want something they can't do: an email whose subject changes when the
problem clears, an announcement worded your way, a to-do item when a sensor goes
quiet, a log of who acknowledged what. For those, write an **automation that reacts
to the alert**.

The rule of thumb from [Building on Alert Redux](Building-on-Alert-Redux) holds:
**the alert is the condition, and the automation is the reaction.** Don't
re-detect the problem in the automation, with its own `for:` and thresholds. Let
the alert decide when something's wrong (with its delays, hysteresis, no-data
handling, snoozing, and suspension), and have the automation act on what the alert
does.

## The shape of a reacting automation

Nearly every one has the same four parts.

### 1. Trigger on the alert's events

Every change to an alert fires an event:

| Event | When | Also carries |
|---|---|---|
| `alert_redux_fired` | it starts firing (or fires again) | `fire_count`, and `fire_data` or `trigger_data` |
| `alert_redux_ended` | it stops firing | `reason`, `duration_seconds`, `fire_count` |
| `alert_redux_acked` | someone acknowledges it | `pre_acked_by`, when supersession did it |
| `alert_redux_unacked` | an acknowledgement is undone, or a snooze runs out | |
| `alert_redux_snoozed` | someone snoozes it | `snoozed_until` |
| `alert_redux_no_data` | its inputs go missing | `missing_inputs` |

Every event also carries `entity_id`, `name`, `priority`, `kind`, `old_state`,
`new_state`, and `user_id` (when a person made the change). The
[README](https://github.com/arkane-systems/ha-alert-redux#events) lists all
thirteen.

**Events or states?** A state trigger on one alert's entity is fine for one alert
and a simple reaction (see
[Doing something when an alert fires](Building-on-Alert-Redux#doing-something-when-an-alert-fires)).
Events are better when:

- **the automation covers many alerts.** One event trigger catches every alert,
  including alerts you add later, and generated alerts that come and go.
- **it needs to know why.** Only the event says whether an alert ended because the
  problem cleared or because its sensor went offline, and who acknowledged it.

Event triggers don't take wildcards, but they do take a list, and a trigger `id`
for each lets you tell them apart later:

```yaml
triggers:
  - trigger: event
    event_type: alert_redux_fired
    id: fired
  - trigger: event
    event_type: alert_redux_ended
    id: ended
```

### 2. Choose which alerts

A condition picks out the alerts this automation is about. By what you can see in
the event:

| Choose by | Condition |
|---|---|
| a few named alerts | `{{ trigger.event.data.entity_id in ['alert_redux.freezer_too_warm', 'alert_redux.fridge_too_warm'] }}` |
| a label | `{{ 'email_alerts' in labels(trigger.event.data.entity_id) }}` |
| a generator | `{{ state_attr(trigger.event.data.entity_id, 'generated_by') == 'sensor.alert_redux_generator_temperature' }}` |
| priority | `{{ trigger.event.data.priority in ['emergency', 'critical'] }}` |
| area | `{{ area_id(trigger.event.data.entity_id) == 'kitchen' }}` |

A **label** is the most flexible choice: give the label to an alert (in its *Area
and labels* section, or a generator's, for all of its alerts) and the automation
covers it, with no automation to edit. A **generator** covers all of that
generator's alerts, including ones made later.

### 3. Branch on what happened

With trigger IDs, a `choose` runs different actions for each event:

```yaml
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: fired
        sequence: [...]
      - conditions:
          - condition: trigger
            id: ended
        sequence: [...]
```

### 4. Use the alert's details

The event data has the basics. The alert's **attributes** have the rest, and
they're up to date when the event arrives (the alert's state is written first):

| You want | Use |
|---|---|
| the alert's name | `trigger.event.data.name` |
| its on message, rendered | `state_attr(trigger.event.data.entity_id, 'message')` (only while it's firing, so not when it ends) |
| what it's about | `state_attr(trigger.event.data.entity_id, 'subject_entity')` |
| where it is | `area_name(trigger.event.data.entity_id)` (generators put each alert in its target's area by default) |
| how long it fired | `trigger.event.data.duration_seconds` (when it ends) |
| who did it | `trigger.event.data.user_id`, which a person entity can turn into a name: `states.person \| selectattr('attributes.user_id', 'eq', trigger.event.data.user_id) \| map(attribute='name') \| first` |

## Things to get right

- **Use `mode: queued`.** The default, `single`, drops a run that arrives while
  another is going, and several alerts often fire or clear together: two rooms
  crossing a threshold, or everything coming back after a power cut.
- **"Ended" isn't always "cleared".** `reason` is `resolved` when the problem went
  away (or a manual or event alert's duration ran out), `no_data` when the alert's
  sensor stopped reporting, `dismissed` when someone dismissed a manual alert, and
  `disabled` when someone disabled it. Telling someone the freezer is fine because
  its thermometer's battery died would be worse than saying nothing.
- **Firing again.** A manual or event alert can fire again while it's still firing:
  `alert_redux_fired` arrives again, with a higher `fire_count`. To act only on the
  first, check `fire_count == 1`.
- **Alerts kept until acknowledged.** A [latching](Keeping-Alerts-Until-Acknowledged)
  alert sends `alert_redux_ended` when its condition clears, with `new_state`
  `latched`, and then `alert_redux_acked` (from `latched`) when someone acknowledges
  it.
- **Snoozing acknowledges too.** Snoozing an active alert sends `alert_redux_snoozed`,
  then `alert_redux_acked`.
- **Don't notify twice.** If the automation replaces one of an alert's notifier
  groups, take that group off the alert: in its notifications section, turn off
  *Use default groups* and choose the others. Choosing none leaves the alert on the
  card only, with the automation doing all the telling.

Before writing an automation, check whether Alert Redux already does the job:

| To | Use instead |
|---|---|
| escalate when nobody responds | an [alert state alert](Escalation-and-Supersession#pattern-escalate-if-nobody-responds) |
| show what's urgent on a lamp or a badge | the [summary sensors](Building-on-Alert-Redux#a-signal-light) |
| reach another device or person | another [notifier group](Designing-Your-Notifications) |
| raise an alert from an automation | a [manual alert](Appliances-and-Chores#clean-laundry-ready) |

## Example: a different email subject when an alert clears ●●

**The problem.** A temperature generator makes one alert per room, and its email
notifications all use the alert's name as the subject, whether the alert is firing
or has cleared. In an inbox that's a column of identical subjects. It would be
clearer to see *Temp Alert: Kitchen* when it fires and *Temp Alert Cleared:
Kitchen* when it's fine again.

**From Alert Redux 1.4.0, the alert can do this itself**, with no automation: in the
generator's **Messages** section, set the **On title** to
`Temp Alert: {{ area_name(target) or target_name }}` and the **Done title** to
`Temp Alert Cleared: {{ area_name(target) or target_name }}`. Every notification
the alerts send then has those titles. See
[Titles](Designing-Your-Notifications#titles).

**Why an automation, then.** Titles go to every member of the alert's groups. An
automation is still the way when the email should differ from the other
notifications, go somewhere the groups don't, or only report some endings (below,
only the resolved ones), and it's how this was done before 1.4.0. It reacts to
`alert_redux_fired` and `alert_redux_ended` and sends the email itself, with any
subject. Here it uses the SMTP integration's `smtp.send_message` action, whose
`title` is the email's subject, but any notify action works the same way.

**The automation:**

```yaml
alias: Temperature alerts by email
description: >-
  Emails the temperature generator's alerts, with one subject when an alert
  fires and another when it clears.
mode: queued
max: 25
triggers:
  - trigger: event
    event_type: alert_redux_fired
    id: fired
  - trigger: event
    event_type: alert_redux_ended
    id: ended
conditions:
  # Only the alerts made by the temperature generator.
  - condition: template
    value_template: >-
      {{ state_attr(trigger.event.data.entity_id, 'generated_by')
         == 'sensor.alert_redux_generator_temperature' }}
  # Only the first fire of a firing.
  - condition: template
    value_template: "{{ trigger.id == 'ended' or trigger.event.data.fire_count == 1 }}"
variables:
  alert: "{{ trigger.event.data.entity_id }}"
  home: "{{ state_attr('zone.home', 'friendly_name') }}"
  place: >-
    {{ area_name(alert)
       or area_name(state_attr(alert, 'subject_entity'))
       or trigger.event.data.name }}
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: fired
        sequence:
          - action: smtp.send_message
            target:
              entity_id: notify.my_email
            data:
              title: "Temp Alert: {{ home }}: {{ place }}"
              message: >-
                {{ state_attr(alert, 'message')
                   or trigger.event.data.name ~ ' is firing.' }}
      - conditions:
          - condition: trigger
            id: ended
        sequence:
          - variables:
              duration: >-
                {% set s = trigger.event.data.duration_seconds | int(0) %}
                {%- set h = s // 3600 %}{% set m = s % 3600 // 60 %}
                {%- if s < 60 %}{{ s }} second{{ '' if s == 1 else 's' }}
                {%- else %}
                {%- if h %}{{ h }} hour{{ '' if h == 1 else 's' }}{{ ' ' if m else '' }}{% endif %}
                {%- if m %}{{ m }} minute{{ '' if m == 1 else 's' }}{% endif %}
                {%- endif %}
          - action: smtp.send_message
            target:
              entity_id: notify.my_email
            data:
              title: >-
                {{ 'Temp Alert Cleared' if trigger.event.data.reason == 'resolved'
                   else 'Temp Alert Ended' }}: {{ home }}: {{ place }}
              message: >-
                {{ trigger.event.data.name }}
                {%- if trigger.event.data.reason == 'resolved' %} cleared
                {%- elif trigger.event.data.reason == 'no_data' %} stopped: its sensor stopped reporting
                {%- elif trigger.event.data.reason == 'disabled' %} was disabled
                {%- else %} was dismissed{% endif %} after {{ duration }}.
```

Change `notify.my_email` to your SMTP recipient's entity, and the generator's sensor
to yours (any of its alerts shows it, in the `generated_by` attribute). Then take the
email group off the generator's alerts, as above.

**What you'll see.** *Temp Alert: Home: Kitchen*, with the alert's own on message,
when the kitchen gets too warm. *Temp Alert Cleared: Home: Kitchen*, with how long
it lasted, when it's back in range. *Temp Alert Ended* instead if the sensor went
offline or someone disabled the alert.

**Variations.**

- **Phones too.** Keep the *Phone* group on the alerts, and use the automation for
  email only. Each does what it's best at: the phone notification has buttons, and
  is replaced and cleared as the alert changes.
- **Several generators.** Change the `==` test to
  `in ['sensor.alert_redux_generator_temperature', 'sensor.alert_redux_generator_water']`,
  or use a label.
- **HTML email.** `smtp.send_message` also takes `html`, for a formatted body, and
  `attachments`, for a camera snapshot.

## The same, with the blueprint ●

The repository has a blueprint, **React to Alert Redux alerts**, that does the
groundwork above: the triggers, choosing the alerts, the first fire only, `mode:
queued`, and the details as variables. You add just the actions.

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Farkane-systems%2Fha-alert-redux%2Fblob%2Fmaster%2Fblueprints%2Fautomation%2Falert_redux%2Freact_to_alerts.yaml)

**Its settings:**

| Section | Setting | Does |
|---|---|---|
| Which alerts | Alerts, Labels, Generators | an alert matching any of them is included; nothing chosen in all three means every alert |
| | Lowest priority | leaves out the alerts below it |
| When an alert fires | Actions | what to do |
| | Every fire | also run when an alert that's already firing fires again |
| When an alert ends | Actions | what to do |
| | Reasons | which reasons count: Resolved, Dismissed, Lost its data, Disabled |
| When an alert is acknowledged | Actions | what to do (snoozing counts) |

**Its variables**, for your actions' templates: `alert` (the entity ID),
`alert_name`, `priority`, `phase` (`fired`, `ended`, or `acked`), `message` (when
it fires), `fire_count`, `reason`, `latched`, `duration` (such as "1 hour 6
minutes") and `duration_seconds`, `area`, `subject_entity`, `user` (the person's
name), and `by_supersession`.

**The example, in the UI:** create an automation from the blueprint, and:

| Setting | Value |
|---|---|
| Generators | the temperature generator's sensor |
| When an alert fires: Actions | *SMTP: Send message* to your recipient, with subject `Temp Alert: {{ area }}` and message `{{ message }}` |
| When an alert ends: Actions | *SMTP: Send message*, with subject `Temp Alert Cleared: {{ area }}` and message `{{ alert_name }} cleared after {{ duration }}.` |
| When an alert ends: Reasons | Resolved only |

**In YAML** (the automation editor's *Edit in YAML*):

```yaml
alias: Temperature alerts by email
use_blueprint:
  path: arkane-systems/react_to_alerts.yaml
  input:
    generators:
      - sensor.alert_redux_generator_temperature
    fired_actions:
      - action: smtp.send_message
        target:
          entity_id: notify.my_email
        data:
          title: "Temp Alert: {{ area }}"
          message: "{{ message }}"
    ended_actions:
      - action: smtp.send_message
        target:
          entity_id: notify.my_email
        data:
          title: "Temp Alert Cleared: {{ area }}"
          message: "{{ alert_name }} cleared after {{ duration }}."
    end_reasons:
      - resolved
```

### More with the blueprint

Each of these is one automation from the blueprint.

**A to-do item when a sensor goes quiet.** An alert that ends because its data went
missing is a device problem to look into. Choose every alert, the reason *Lost its
data* only, and as the ended action:

```yaml
- action: todo.add_item
  target:
    entity_id: todo.home_maintenance
  data:
    item: "Check the sensor for {{ alert_name }}"
    description: "{{ subject_entity }} stopped reporting after {{ duration }} of alerting."
```

**Announce urgent alerts, worded your way.** Lowest priority *Critical*, and as the
fired action:

```yaml
- action: tts.speak
  target:
    entity_id: tts.home_assistant_cloud
  data:
    media_player_entity_id: media_player.kitchen_speaker
    message: "Attention: {{ alert_name }}{{ ' in the ' ~ area if area else '' }}."
```

**Tell someone who acknowledged an alert.** Lowest priority *Critical*, and as the
acknowledged action, a notification to whoever's in charge (the logbook already
records acknowledgements; this tells someone straight away):

```yaml
- action: notify.mobile_app_bobs_phone
  data:
    title: "{{ alert_name }}"
    message: >-
      {{ 'Acknowledged by ' ~ user if user
         else 'Acknowledged along with the alert that supersedes it' if by_supersession
         else 'Acknowledged' }}.
```
