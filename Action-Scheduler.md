# How to schedule an action?

## Scheduling an Action
`MSCCoreLibrary.TimeScheduler.ScheduleAction(int hour, int minute, Action action);`

**hour**, **minute** specify the time the action should happen.  
_Please note that execution at this time is not guaranteed. When sleeping or saving/reloading the game skips time. Actions missed due to skipping get executed immediately after the skipping._

**action** is the action which gets invoked at the set time.

### Optional Arguments
**[[GameTime.Days](GameTime-Class)]** `day` If this is set, `action` only gets invoked on the specified days. See [GameTime.Days](GameTime-Class) for more info.

**[bool]** `oneTimeAction` If true, the action gets unscheduled after first execution so it only runs once.

## Unscheduling an Action
`MSCCoreLibrary.TimeScheduler.UnscheduleAction(ScheduledAction action);`

Unregisters specified `action`.

## Notes
Scheduled Actions are not saved by MSCCoreLibrary. You are responsible for registering your actions on each game start. If you register an Action which would've been invoked in between saving and loading, action scheduler will invoke it for you.

## Extras
**[List<ScheduledAction>]** `ScheduledActions` Read-only list of all actions currently scheduled, from all loaded mods.
