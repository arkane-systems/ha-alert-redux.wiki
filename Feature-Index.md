# Feature Index

Which recipes show each feature. For what every setting does, see the
[README](https://github.com/arkane-systems/ha-alert-redux#readme).

## Kinds

| Kind | Recipes |
|---|---|
| **State** | [Garage door left open](Security-and-Doors#garage-door-left-open), [Front door unlocked](Security-and-Doors#front-door-unlocked), [Public locks unlocked at night](Security-and-Doors#public-locks-unlocked-at-night), [Door open, then left open](Security-and-Doors#door-open-then-left-open), [Water leak](Leaks-and-Climate#water-leak), [Smoke detected](Leaks-and-Climate#smoke-detected), [Craft room hotplate left on](Appliances-and-Chores#craft-room-hotplate-left-on), [Device offline](Devices-and-Infrastructure#device-offline), [Power cut](Devices-and-Infrastructure#power-cut), [Medication not taken](Reminders-and-Household-Events#medication-not-taken), [Vacation mode on](Reminders-and-Household-Events#vacation-mode-on) |
| **Threshold** | [Freezer too warm](Leaks-and-Climate#freezer-too-warm), [Server room overheated](Leaks-and-Climate#server-room-overheated), [Bathroom humidity](Leaks-and-Climate#bathroom-humidity-on-the-card-only), [Pool pump power low](Appliances-and-Chores#pool-pump-power-low), [A chain of thresholds](Escalation-and-Supersession#pattern-a-chain-of-thresholds) |
| **Template** | [Alarm not armed while away](Security-and-Doors#alarm-not-armed-while-away), [Window open while the heating is on](Security-and-Doors#window-open-while-the-heating-is-on), [Filter change due](Appliances-and-Chores#filter-change-due), [Zigbee bridge down](Devices-and-Infrastructure#zigbee-bridge-down), [Integration in trouble](Devices-and-Infrastructure#integration-in-trouble) |
| **On/off** | [Dishwasher needs emptying](Appliances-and-Chores#dishwasher-needs-emptying), [Car charging interrupted](Appliances-and-Chores#car-charging-interrupted) |
| **Alert state** | [Leak not acknowledged](Leaks-and-Climate#leak-not-acknowledged), [Smoke detected](Leaks-and-Climate#smoke-detected) (the companion), [A leak that dried](Keeping-Alerts-Until-Acknowledged#a-leak-that-dried) |
| **Trigger** | [Motion while away](Security-and-Doors#motion-while-away), [Backup failed](Devices-and-Infrastructure#backup-failed), [Doorbell while you're out](Reminders-and-Household-Events#doorbell-while-youre-out), [Recycling tomorrow](Reminders-and-Household-Events#garbage-day) (a calendar trigger) |
| **Bus event** | [Errors in the log](Devices-and-Infrastructure#errors-in-the-log) |
| **Manual** | [Clean laundry ready](Appliances-and-Chores#clean-laundry-ready), [Garbage day](Reminders-and-Household-Events#garbage-day), [Package delivered](Reminders-and-Household-Events#package-delivered) |
| **Generators** | [Monitored appliances tripped](Devices-and-Infrastructure#monitored-appliances-tripped), [Low batteries everywhere](Devices-and-Infrastructure#low-batteries-everywhere), [Every leak sensor](Generators#every-leak-sensor), [Door open and left open, for every door](Generators#door-open-and-left-open-for-every-door) |

## Settings and techniques

| Feature | Recipes |
|---|---|
| Delay before firing | [Garage door left open](Security-and-Doors#garage-door-left-open), [Alarm not armed while away](Security-and-Doors#alarm-not-armed-while-away), [Freezer too warm](Leaks-and-Climate#freezer-too-warm), [Craft room hotplate left on](Appliances-and-Chores#craft-room-hotplate-left-on), [Zigbee bridge down](Devices-and-Infrastructure#zigbee-bridge-down) |
| Delay before ending | [Window open while the heating is on](Security-and-Doors#window-open-while-the-heating-is-on), [Door open, then left open](Security-and-Doors#door-open-then-left-open) |
| Extra condition | [Public locks unlocked at night](Security-and-Doors#public-locks-unlocked-at-night), [Pool pump power low](Appliances-and-Chores#pool-pump-power-low), [Medication not taken](Reminders-and-Household-Events#medication-not-taken) |
| Condition on a trigger | [Motion while away](Security-and-Doors#motion-while-away), [Errors in the log](Devices-and-Infrastructure#errors-in-the-log), [Backup failed](Devices-and-Infrastructure#backup-failed) |
| Hysteresis | [Freezer too warm](Leaks-and-Climate#freezer-too-warm), [Bathroom humidity](Leaks-and-Climate#bathroom-humidity-on-the-card-only), [Low batteries everywhere](Devices-and-Infrastructure#low-batteries-everywhere) |
| No-data grace period, missing data | [Freezer too warm](Leaks-and-Climate#freezer-too-warm), [Zigbee bridge down](Devices-and-Infrastructure#zigbee-bridge-down), [Car charging interrupted](Appliances-and-Chores#car-charging-interrupted) |
| `unavailable` as the state | [Device offline](Devices-and-Infrastructure#device-offline) |
| Unacknowledgeable | [Smoke detected](Leaks-and-Climate#smoke-detected), [Medication not taken](Reminders-and-Household-Events#medication-not-taken), [Vacation mode on](Reminders-and-Household-Events#vacation-mode-on) |
| Keep until acknowledged (latching) | [Freezer warm overnight](Leaks-and-Climate#freezer-warm-overnight), [Smoke detected](Leaks-and-Climate#smoke-detected), [Power cut](Devices-and-Infrastructure#power-cut), [A leak that dried](Keeping-Alerts-Until-Acknowledged#a-leak-that-dried) |
| Supersession | [Door open, then left open](Security-and-Doors#door-open-then-left-open), [Smoke detected](Leaks-and-Climate#smoke-detected), [A chain of thresholds](Escalation-and-Supersession#pattern-a-chain-of-thresholds), [Door open and left open, for every door](Generators#door-open-and-left-open-for-every-door) |
| Propagation, pre-acknowledgement | [Door open, then left open](Security-and-Doors#door-open-then-left-open), [Escalation and Supersession](Escalation-and-Supersession#how-supersession-works) |
| Escalation | [Leak not acknowledged](Leaks-and-Climate#leak-not-acknowledged), [A leak that dried](Keeping-Alerts-Until-Acknowledged#a-leak-that-dried), [Escalation and Supersession](Escalation-and-Supersession#pattern-escalate-if-nobody-responds) |
| Subject entity | [Alarm not armed while away](Security-and-Doors#alarm-not-armed-while-away), [Integration in trouble](Devices-and-Infrastructure#integration-in-trouble), [Clean laundry ready](Appliances-and-Chores#clean-laundry-ready) |
| Fire data | [Package delivered](Reminders-and-Household-Events#package-delivered) |
| Ending by itself (manual) | [Package delivered](Reminders-and-Household-Events#package-delivered) |
| Dismissable from the card | [Clean laundry ready](Appliances-and-Chores#clean-laundry-ready), [Garbage day](Reminders-and-Household-Events#garbage-day), [Package delivered](Reminders-and-Household-Events#package-delivered) |
| Generator targets: labels / domains and device classes / exclusions | [Monitored appliances tripped](Devices-and-Infrastructure#monitored-appliances-tripped) / [Low batteries everywhere](Devices-and-Infrastructure#low-batteries-everywhere) / [Low batteries everywhere](Devices-and-Infrastructure#low-batteries-everywhere) |
| Area and labels (placement) | [Monitored appliances tripped](Devices-and-Infrastructure#monitored-appliances-tripped), [Door open and left open, for every door](Generators#door-open-and-left-open-for-every-door), [A card for each room](Building-on-Alert-Redux#a-card-for-each-room) |

## Notifications

| Feature | Recipes |
|---|---|
| Notifier groups | [Getting Started](Getting-Started#notifier-groups), [Designing Your Notifications](Designing-Your-Notifications#notifier-groups-who-is-told) |
| Choosing groups per alert | [Water leak](Leaks-and-Climate#water-leak), [Motion while away](Security-and-Doors#motion-while-away), [Medication not taken](Reminders-and-Household-Events#medication-not-taken) |
| Card only (no groups) | [Bathroom humidity](Leaks-and-Climate#bathroom-humidity-on-the-card-only), [Vacation mode on](Reminders-and-Household-Events#vacation-mode-on) |
| Reminder schedules | [Water leak](Leaks-and-Climate#water-leak), [Window open while the heating is on](Security-and-Doors#window-open-while-the-heating-is-on), [Filter change due](Appliances-and-Chores#filter-change-due), [Designing Your Notifications](Designing-Your-Notifications#reminders-how-often) |
| Message templates | [Alarm not armed while away](Security-and-Doors#alarm-not-armed-while-away), [Window open while the heating is on](Security-and-Doors#window-open-while-the-heating-is-on), [Designing Your Notifications](Designing-Your-Notifications#messages-what-they-say) |
| Notification titles | [Designing Your Notifications](Designing-Your-Notifications#titles), [A different email subject when an alert clears](Reacting-to-Alerts#example-a-different-email-subject-when-an-alert-clears-) |
| Card message | [Server room overheated](Leaks-and-Climate#server-room-overheated), [Integration in trouble](Devices-and-Infrastructure#integration-in-trouble) |
| `latched` in messages | [Power cut](Devices-and-Infrastructure#power-cut), [Smoke detected](Leaks-and-Climate#smoke-detected) |
| Buttons | [Garage door left open](Security-and-Doors#garage-door-left-open), [Water leak](Leaks-and-Climate#water-leak), [Craft room hotplate left on](Appliances-and-Chores#craft-room-hotplate-left-on), [Filter change due](Appliances-and-Chores#filter-change-due), [Medication not taken](Reminders-and-Household-Events#medication-not-taken) |
| Only from an unlocked phone | [Front door unlocked](Security-and-Doors#front-door-unlocked), [Public locks unlocked at night](Security-and-Doors#public-locks-unlocked-at-night) |
| Quiet hours | [Getting Started](Getting-Started#defaults), [Designing Your Notifications](Designing-Your-Notifications#quiet-hours-when) |
| Throttling | [Errors in the log](Devices-and-Infrastructure#errors-in-the-log), [Designing Your Notifications](Designing-Your-Notifications#throttling-not-too-much) |
| iPhone interruption levels | [Leak not acknowledged](Leaks-and-Climate#leak-not-acknowledged), [Smoke detected](Leaks-and-Climate#smoke-detected), [Designing Your Notifications](Designing-Your-Notifications#iphone-interruption-levels) |
| The alert's icon on Android | [Designing Your Notifications](Designing-Your-Notifications#the-alerts-icon-on-android) |
| Images in notifications | [Doorbell while you're out](Reminders-and-Household-Events#doorbell-while-youre-out) |

## Operating and building on

| Feature | Where |
|---|---|
| Snooze, suspend, disable | [Taking Alerts Out of Service](Taking-Alerts-Out-of-Service) |
| Actions on labels and areas | [Taking Alerts Out of Service](Taking-Alerts-Out-of-Service#cleaning-the-windows) |
| Firing and dismissing from automations | [Clean laundry ready](Appliances-and-Chores#clean-laundry-ready), [Package delivered](Reminders-and-Household-Events#package-delivered) |
| Assist voice commands | [Voice Control](Voice-Control#assist) |
| Alexa and Google proxies | [Voice Control](Voice-Control#alexa-and-google-home) |
| The card and its options | [Building on Alert Redux](Building-on-Alert-Redux#dashboards) |
| Summary sensors | [Building on Alert Redux](Building-on-Alert-Redux#a-signal-light) |
| Events and automations | [Building on Alert Redux](Building-on-Alert-Redux#doing-something-when-an-alert-fires), [Reacting to Alerts](Reacting-to-Alerts) |
| The React to Alert Redux alerts blueprint | [Reacting to Alerts](Reacting-to-Alerts#the-same-with-the-blueprint-) |
| Export and import | [Getting Started](Getting-Started#importing-a-recipe), [Keeping Alerts in Version Control](Keeping-Alerts-in-Version-Control) |
| Converters | [Migrating from alert and Alert2](Migrating-from-alert-and-Alert2) |
