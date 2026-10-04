# Building on Alert Redux

Alerts are entities, with states, attributes, and events, so the rest of Home
Assistant can use them: dashboards, automations, lights, history. The rule of thumb:
**make the condition an alert, and hang everything else off the alert**, rather than
building a second alerting system out of template sensors and automations.

## Dashboards

### The main card

```yaml
type: custom:alert-redux-card
title: Alerts
```

It shows every firing alert, most important first, with acknowledge, snooze,
dismiss (for dismissable manual alerts), and the alert's own buttons. Superseded
alerts fold under their superseders; alerts without data are listed at the bottom;
disabled alerts are counted. Click an alert's name for its details.

Options, all optional (also in the card's visual editor):

| Option | Does |
|---|---|
| `title` | the card's heading |
| `snooze_durations` | the snooze menu, in minutes (default `[15, 30, 60, 120, 240]`) |
| `areas` | only alerts in these areas (area IDs) |
| `labels` | only alerts with one of these labels (label IDs) |
| `hide_acknowledged` | start with acknowledged alerts hidden |
| `priorities` | start showing only these priorities |

### A card for each room

Give alerts an **area** (their *Area and labels* section, or the entity's settings
page; generators can use their target's area), then put a card on each room's
dashboard scoped to it:

```yaml
type: custom:alert-redux-card
title: Kitchen alerts
areas: [kitchen]
```

`areas` and `labels` set the card's **scope**: alerts outside it are left out of the
card entirely, including the no-data list and the disabled count. With both, an
alert must match each.

### A wall tablet for what matters

```yaml
type: custom:alert-redux-card
title: Needs attention
priorities: [emergency, critical, warning]
hide_acknowledged: true
snooze_durations: [30, 60, 240, 1440]
```

`priorities` and `hide_acknowledged` set the starting state of the card's filter
buttons, which anyone can change while looking at it; the card says how many
alerts they're hiding.

### The admin card

```yaml
type: custom:alert-redux-admin-card
title: All alerts
page_size: 20
```

Every alert, firing or not, by priority, with its kind and state. Admins can add,
edit, delete, disable, enable, and suspend alerts, and export and import them. Each
row's **Summary** button describes the alert's settings in plain words.

### Colours

The priority colours can be changed in a theme, with `alert-redux-emergency-color`,
`alert-redux-critical-color`, `alert-redux-warning-color`,
`alert-redux-notice-color`, and `alert-redux-informational-color`.

### Other cards

Every alert carries the label **Alert Redux**, so any card that takes targets can
cover all alerts, including ones added later. An **Activity** (logbook) card with
that label as its target is an alert history: who acknowledged what, when things
fired and ended, snoozes, suspensions, and supersession.

## A signal light

Nine **summary sensors** summarise every alert, so an automation only needs to follow
one entity:

| Sensor | State |
|---|---|
| `sensor.alert_redux_highest_priority` | the highest priority among firing alerts, or `none` |
| `sensor.alert_redux_highest_unacked_priority` | the same, among unacknowledged alerts (active or latched) that aren't superseded |
| `sensor.alert_redux_firing` | how many are firing |
| `sensor.alert_redux_active` | how many are unacknowledged (not counting superseded ones) |
| `sensor.alert_redux_acknowledged` | how many are acknowledged |
| `sensor.alert_redux_latched` | how many are latched |
| `sensor.alert_redux_superseded` | how many a firing alert supersedes |
| `sensor.alert_redux_no_data` | how many are missing data |
| `sensor.alert_redux_disabled` | how many are disabled or suspended |

Each count sensor lists its alerts in `entity_ids`.

A lamp in the hall that shows the most serious unacknowledged alert, and goes off
when everything's been acknowledged:

```yaml
alias: Alert signal light
triggers:
  - trigger: state
    entity_id: sensor.alert_redux_highest_unacked_priority
actions:
  - choose:
      - conditions: "{{ trigger.to_state.state in ['none', 'informational'] }}"
        sequence:
          - action: light.turn_off
            target:
              entity_id: light.hall_signal
    default:
      - action: light.turn_on
        target:
          entity_id: light.hall_signal
        data:
          color_name: >-
            {{ {'emergency': 'red', 'critical': 'orange', 'warning': 'yellow',
                'notice': 'green'}[trigger.to_state.state] }}
```

This one ignores Informational, so status alerts like
[Vacation mode on](Reminders-and-Household-Events#vacation-mode-on) don't light it.
Superseded alerts don't count, so acknowledging the alert you can see turns the
light off.

A badge on a dashboard: an entity badge on `sensor.alert_redux_active`, with a
visibility condition that it's above 0.

## Doing something when an alert fires

| To react to | Use |
|---|---|
| one alert starting, ending, being acknowledged | a **state** trigger on the alert entity |
| why it ended, who acknowledged it, what fired it | an **event** trigger on its `alert_redux_*` event |
| anything urgent, across all alerts | the summary sensors |

**Flash the lights red when there's smoke**, using the alert's state:

```yaml
alias: Smoke lights
triggers:
  - trigger: state
    entity_id: alert_redux.smoke_detected
    to: active
actions:
  - action: light.turn_on
    target:
      floor_id: [ground_floor, first_floor]
    data:
      color_name: red
      brightness_pct: 100
      flash: long
```

**Unlock the doors** for the fire brigade at the same time, or turn off the HVAC so
it doesn't spread smoke: more actions in the same automation.

**Log why things ended**, using the events: every change fires an event
(`alert_redux_fired`, `_ended`, `_acked`, `_snoozed`, and more), carrying the
alert's `entity_id`, `name`, `priority`, the old and new states, and the user, if
one made the change. `alert_redux_ended` adds the `reason` (`resolved`,
`dismissed`, `no_data`, `disabled`) and how long it fired.

```yaml
alias: Note long alerts
triggers:
  - trigger: event
    event_type: alert_redux_ended
conditions:
  - "{{ trigger.event.data.reason == 'resolved' and trigger.event.data.duration_seconds > 3600 }}"
actions:
  - action: logbook.log
    data:
      name: "{{ trigger.event.data.name }}"
      message: "cleared after {{ (trigger.event.data.duration_seconds / 3600) | round(1) }} hours"
```

**Announce a new Emergency alert on the TV**, for any alert:

```yaml
alias: Emergency on the TV
triggers:
  - trigger: event
    event_type: alert_redux_fired
conditions:
  - "{{ trigger.event.data.priority == 'emergency' }}"
actions:
  - action: notify.living_room_tv
    data:
      title: "{{ trigger.event.data.name }}"
      message: "{{ state_attr(trigger.event.data.entity_id, 'message') }}"
```

(A simpler way: a *TV* notifier group, chosen by your Emergency alerts.)

**Raise an alert from an automation** that only an automation can detect: a
[manual alert](Appliances-and-Chores#clean-laundry-ready), fired with
`alert_redux.fire` and ended with `alert_redux.dismiss`.

## Templates on alerts

Alert attributes are useful in templates elsewhere:

```jinja
{# Names of everything firing and unacknowledged #}
{{ state_attr('sensor.alert_redux_active', 'entity_ids')
   | map('state_attr', 'friendly_name') | join(', ') }}

{# How long the freezer alert has been firing #}
{{ relative_time(as_datetime(state_attr('alert_redux.freezer_too_warm', 'firing_since'))) }}
```

Each alert has attributes such as `priority`, `firing_since`, `fire_count`,
`message` (rendered, while firing), `last_acked_by`, `snoozed_until`,
`superseded_by`, and for condition alerts `missing_inputs`; the
[README](https://github.com/arkane-systems/ha-alert-redux#alerts) has the full
list.

## Using an AI agent

An agent that can reach your Home Assistant (for example through HA-MCP) can create
and manage alerts for you, if it knows how. The repository includes an **agent
skill** that teaches it: see the
[README](https://github.com/arkane-systems/ha-alert-redux#using-alert-redux-from-an-ai-agent).
Ask it for any of the recipes in this wiki by name.
