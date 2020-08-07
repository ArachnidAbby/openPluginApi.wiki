## What is the scheduler?
The scheduler is used to schedule events that can be run later in your code. You can schedule events such as a "render" event that can be run in your game loop.


***


## All Methods

scheduler()

scheduler().addEvent(eventName : str)

scheduler().schedule(eventName : str, PluginObj, func)

scheduler().getScheduled(eventName : str)

scheduler().pop(eventName : str, index : int)

## How to use

You first want to create a scheduler object `scheduler = OpenPluinApi.schedule.scheduler()`. Then you create an event `scheduler.addEvent("render")`. After you have these two things in your plugin you want to create a decorator and inside the decorator function you have to add `schedule.schedule('render', self, func)`