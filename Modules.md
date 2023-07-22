# Modules
Modules are defined as static variables in the [main class](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/Artemis.java).

There are currently 5 first-party modules in Artemis.
- `SyncScheduler` - A synchronous scheduler which guarantees sequential processing
- `AsyncScheduler` - An asynchronous scheduler with multiple threads
- `EventManager` - Handles the calling of events and registration of listners
- `LevelManager` - Manages the levels of this game instance
- `SessionManager` - Handles session-related tasks

## SyncScheduler
[SyncScheduler](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/task/lifecycle/SyncScheduler.java)
is a synchronous scheduler with only one thread.
This scheduler is used to handle tasks which require sequential processing.

For example, applying gravity to the acceleration of objects and applying the acceleration to the location of objects
should happen in sequential order. Therefore, [GravityTask](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/task/physics/GravityTask.java)
 and [MovementTask](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/task/physics/MovementTask.java)
require to be in the same thread, which can only be guaranteed by using the synchronous scheduler.

The scheduler has an arbitrary accuracy (defaults to 1ms). 
This accuracy is the amount of time the scheduler will sleep between each loop of calling every task.
Tasks can designate a higher interval, if they do not require to be called every tick.

### Scheduling tasks
This also applies to `AsyncScheduler`.

You can schedule tasks by either using an anonymous class, or using a dedicated class.
Anonymous tasks can be useful for quick debugging tasks, such as printing a property of an object every few seconds.
Dedicated tasks are used to define regular behavior the engine should execute every specified interval.

Using an anonymous class:
    
    // Using TaskAdapter is easier compared to implementing every method in Task
    Artemis.getSyncScheduler().registerTask(new TaskAdapter() {
        @Override
        public void execute(@Nonnull Duration delta) {
            System.out.println("This task took " + delta.getStandardSeconds() + " seconds to execute.");
        }
    });

Using a dedicated class:

    public class MyTask extends TaskAdapter {
        @Override
        public void execute(@Nonnull Duration delta) {
            System.out.println("This task took " + delta.getStandardSeconds() + " seconds to execute.");
        }
        
        @Override
        @Nonnull
        public Duration getInterval() {
            return Duration.standardSeconds(3); // This will set the interval to 3 seconds
        }
    }

For the first execution, the scheduler will wait for the interval to pass before calling the task.
Thus, self-cancelling tasks can be used as a delayed one-time task.
Although this is not recommended, since the scheduler was not built for this purpose.

    // This is not recommended
    public class OneTimeTask extends TaskAdapter {
        @Override
        public void execute(@Nonnull Duration delta) {
            System.out.println("This will only be printed once.");
        }

        @Override
        @Nonnull
        public Duration getInterval() {
            return Duration.standardSeconds(5); // Task will be executed once after 5 seconds
        }

        @Override
        public void onRegistered(@Nonnull Scheduler scheduler) {
            scheduler.unregisterTask(this);
        }
    }

## AsyncScheduler
[AsyncScheduler](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/task/lifecycle/AsyncScheduler.java)
is an asynchronous scheduler with multiple threads.
Tasks are distributed evenly by using a repeating counter which iterates between 0 and the number of threads.

Asynchronous scheduling also provides resilience in the sense that if a certain task causes an exception and
forces the thread to stop, other threads of the scheduler will be unharmed and continue to execute.

Currently, `AsyncScheduler` is implemented by utilizing multiple instances of `SyncScheduler`, and performing bulk operations to each scheduler.

This has a minute side effect where when `Task#onRegistered(Scheduler)` is called, the `SyncScheduler` instance will be given
(the actual scheduler thread which the task was designated to), instead of the `AsyncScheduler` instance.

## EventManager
[EventManager](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/event/lifecycle/EventManager.java)
handles the processing of [events](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/event/Event.java)
and [listeners](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/event/listener/Listener.java).

### Events

Events can be used to communicate data between classes, trigger consequences of an action, or invoke the action itself.
Events can be created by implementing the `Event` interface.

    public class MyEvent implements Event {
        public MyEvent(@Nonnull String message) {
            this.message = message;
        }

        @Nonnull
        private final String message;

        @Nonnull
        public String getMessage() {
            return message;
        }
    }

### Listeners

You can handle the event by implementing the `Listener` interface.
The naming convention for handler methods is `onSomethingHappened()` for `SomethingHappenedEvent`.

    public class MyListener implements Listener {
        // The annotation lets the event manager know this method handles your event
        @EventHandler
        public void onMyEvent(@Nonnull MyEvent event) {
            System.out.println(event.getMessage());
        }
    }

Remember to register your listener to the `EventManager` or the listener won't be recognized by the manager.

    Artemis.getEventManager().registerListener(new MyListener());

If you do not want to manually register the listener every time, you can internalize this in the constructor of your listener.
_This is not recommended, as it makes managing the listener more difficult._

     public class MyAutomaticListener implements Listener {
        public MyAutomaticListener() {
            // Automatically registers the listener upon instantiation
            Artemis.getEventManager().registerListener(this);
        }

        @EventHandler
        public void onMyEvent(@Nonnull MyEvent event) {
            System.out.println(event.getMessage());
        }
    }

    new MyAutomaticListener(); // Simply creating a new instance will register your listener

### Cancellable

Events can also implement the [Cancellable](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/event/Cancellable.java)
interface. Cancellable events can be declared cancelled by a lower priority listener, which is **usually** respected by higher priority listeners.
To check if your event has been cancelled, simply call `Cancellable#isCancelled()`.

### Priorities

[HandlerPriority](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/event/listener/HandlerPriority.java)
defines the order the handler methods are called in. Lower priority listeners are guaranteed to be called earlier than higher priority listeners.
The default priority is `HandlerPriority#NORMAL`.

To designate a priority to your handler method, simply pass the value to the annotation.

    @EventHandler(priority = HandlerPriority.EARLY)
    public void onEvent(@Nonnull Event event);

### Credits

The event manager architecture was engineered from Wouter Kistemaker's event manager design.
Special thanks to Mr. Kistemaker for making his work public.

[Original design](https://github.com/wouterkistemaker/EventManager)

## LevelManager
[LevelManager](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/level/lifecycle/LevelManager.java)
handles the open levels of your game. Levels are stored in a `Set<Level>` within the manager.

### Accessing a level
There are several methods to access your level.

## SessionManager
[SessionManager](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/network/SessionManager.java)
handles the session state of your game.
