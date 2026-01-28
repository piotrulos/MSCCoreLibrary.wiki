# GameTime Class

## Getting Time and Date
* **[int]** `Hour` Current ingame hour from 0 - 23

* **[int]** `Minute` Current ingame minute from 0-59

* **[[Days](enum-Days)]** `Day` Current ingame day from Monday to Sunday

* **[bool]** `IsWeekend` True if its currently Saturday or Sunday

* **[bool]** `IsWeekday` True if its currently Monday to Friday

* **[string]** `CurrentTime` Formatted string (hh:mm) containing current time of day

## Invoking Actions on Day Change
Add your action (`void(Days day)`) to event `OnNextDay`. 

`day` is the day which the game changed to.

#### Example:
`MSCCoreLibrary.GameTime.OnNextDay += (day) => ModConsole.Log($"It's now {day}");`