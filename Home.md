# Alert Redux cookbook

**Alert Redux** is a Home Assistant integration for alerts: the things your home
should tell you about, and keep telling you about until someone deals with them. A
door left open, a freezer warming up, a leak, a bridge gone offline, the bins to put
out. It replaces the built-in `alert` integration, and everything is set up in the
UI.

![The Alert Redux card, in the light and dark themes](https://raw.githubusercontent.com/arkane-systems/ha-alert-redux/master/assets/screenshots/hero.png)

This wiki is a **cookbook**: real household problems, and how to solve them with
Alert Redux. The [README](https://github.com/arkane-systems/ha-alert-redux#readme)
says what every setting does; the pages here say when you'd reach for it.

- **Considering Alert Redux?** Start with [Why Alert Redux?](Why-Alert-Redux).
- **Just installed it?** [Getting Started](Getting-Started) sets up notifications
  and your first alert, then [Choosing an Alert Kind](Choosing-an-Alert-Kind) helps
  with the next ones.
- **Looking for something particular?** The recipes are grouped by theme in the
  sidebar, and the [Feature Index](Feature-Index) lists which recipes show each
  feature.
- **Coming from `alert` or Alert2?** See
  [Migrating from alert and Alert2](Migrating-from-alert-and-Alert2).

## How the recipes work

Each recipe is a scenario, marked by how much it asks of you:

| Mark | Level |
|---|---|
| ● | **Basic**: one alert, a few settings. |
| ●● | **Intermediate**: conditions, templates, buttons, or a less obvious kind. |
| ●●● | **Advanced**: several alerts working together, or generators. |

And each has the same parts: **the problem**, **why this kind**, the settings to
make **in the UI**, the same alert as a file **to import**, **what you'll see**, and
**variations**. The import files assume three notifier groups named *Phone*,
*Speakers*, and *Persistent*; [Getting Started](Getting-Started#notifier-groups)
sets them up, and shows how to import a recipe.

## A learning path

To learn Alert Redux from the ground up, work through these in order. Each adds
one or two ideas to the ones before.

1. [Garage door left open](Security-and-Doors#garage-door-left-open): a state, a
   delay, and a button. (The first alert in [Getting Started](Getting-Started).)
2. [Water leak](Leaks-and-Climate#water-leak): priorities, and choosing who's told.
3. [Zigbee bridge down](Devices-and-Infrastructure#zigbee-bridge-down): an alert
   about your system itself.
4. [Freezer too warm](Leaks-and-Climate#freezer-too-warm): a threshold, with
   hysteresis, and riding out missing data.
5. [Clean laundry ready](Appliances-and-Chores#clean-laundry-ready): a manual alert
   that your automations raise and clear.
6. [Package delivered](Reminders-and-Household-Events#package-delivered): a manual
   alert that ends by itself, with data in its message.
7. [Motion while away](Security-and-Doors#motion-while-away): an alert that fires
   on a trigger, for a while.
8. [Alarm not armed while away](Security-and-Doors#alarm-not-armed-while-away):
   templates, and a message that explains what's wrong.
9. [Dishwasher needs emptying](Appliances-and-Chores#dishwasher-needs-emptying):
   separate criteria for on and off.
10. [Leak not acknowledged](Leaks-and-Climate#leak-not-acknowledged): escalating
    when nobody responds.
11. [Door open, then left open](Security-and-Doors#door-open-then-left-open): two
    alerts, one superseding the other.
12. [Freezer warm overnight](Leaks-and-Climate#freezer-warm-overnight): an alert
    kept until someone acknowledges it.
13. [Smoke detected](Leaks-and-Climate#smoke-detected): an alert that can't be
    silenced, and a companion that remembers it.
14. [Low batteries everywhere](Devices-and-Infrastructure#low-batteries-everywhere):
    a generator, making one alert per battery.

Then read the pattern pages, starting with
[Designing Your Notifications](Designing-Your-Notifications).

## Where else to look

- [README](https://github.com/arkane-systems/ha-alert-redux#readme): the reference
  for every setting, action, event, and attribute.
- [Specification](https://github.com/arkane-systems/ha-alert-redux/blob/master/docs/SPEC.md):
  the full design, with the reasons for it.
- [Issues](https://github.com/arkane-systems/ha-alert-redux/issues): problems,
  questions, and feature requests.
- Using an AI agent with Home Assistant? Alert Redux ships an
  [agent skill](https://github.com/arkane-systems/ha-alert-redux#using-alert-redux-from-an-ai-agent)
  that teaches it all of this.
