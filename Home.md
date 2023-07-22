# Artemis
Welcome to the Artemis wiki!

Artemis is a lightweight 3D game engine designed to minimize the development time of games.
Users with game development experience can skip directly to [Advanced Setup](https://github.com/themrsung/Artemis/wiki#advanced-setup).

## Getting Started
This section is reserved for novice developers who are relatively new to Java.

Artemis offers robust scheduling, event management, and session management capability to developers.
Features are built into [modules](https://github.com/themrsung/Artemis/wiki/Modules).
Accessing a module can be done by a static getter method in the [main class](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/Artemis.java).

Let's register a basic task which prints "Hello world" every 3 seconds.

    // Using the asynchronous scheduler is recommended for trivial tasks
    Artemis.getAsyncScheduler().registerTask(new TaskAdapter() {
        // TaskAdapter is an adapter class for the interface Task
        // Adapter classes make implementing interfaces easier

        @Override
        public void execute(@Nonnull Duration delta) {
            // Delta gives you the exact amount of time the scheduler took to execute this task
            System.out.println("Hello world");
        }

        @Override
        @Nonnull
        public Duration getInterval() {
            // Artemis uses joda-time for time related data classes
            return Duration.standardSeconds(3);
        }
    });

Now that you know how to handle tasks, let's make a simple event and call it.
Create an empty class and name it whatever you want. I'll be using `GameStartedEvent` as an example.

    // This will be our event
    public class GameStartedEvent implements Event {
        public GameStartedEvent() {
            // This sets the time of this event to the current system time
            this.time = DateTime.now();
        }

        @Nonnull
        private final DateTime time;

        @Nonnull
        public DateTime getTime() {
            return time;            
        }
    }

Now we need to handle the event, or nothing will happen when we call it.
Let's register a simple listener.

    // Define a listener class
    public class GameStartedListener implements Listener {
        // This annotation tells the event manager that this method is a handler method
        @EventHandler
        public void onGameStarted(@Nonnull GameStartedEvent event) {
            // This will print the time of the event to the console
            System.out.println("The game was started at " + event.getTime());
        }
    }

    // Register the listener
    Artemis.getEventManager().registerListener(new GameStartedListener());

Now, we'll have to call the event when the game starts.
Go to `Artemis#start()` and add this line.

    // Inside the main class 'Artemis'
    public static void start() {
        //
        // Default engine code omitted. Do not delete the existing code!
        //

        /////////////////////////////////////////////////
        ////////////// START OF DEBUG CODE //////////////
        /////////////////////////////////////////////////
        
        // Putting all debug code here makes removing it later easier

        // This line will call the new event
        getEventManager().callEvent(new GameStartedEvent()); // In Java, you don't have to reference the class when you're inside it

        /////////////////////////////////////////////////
        //////////////// END OF DEBUG CODE //////////////
        /////////////////////////////////////////////////

    }

Now when you start the engine, `Artemis#start()` will call `EventManager#callEvent(Event)`,
which will cause `GameStartedListener#onGameStarted(GameStartedEvent)` to be invoked,
printing the time to the console.

TODO add examples for creating an object and level

## Advanced Setup
This section is written for advanced developers who just want to get started.

`Artemis` has a static architecture. Every module and global variable is declared as static,
and can be accessed through static getter methods in the [main class](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/Artemis.java).

Module information can be found [here](https://github.com/themrsung/Artemis/wiki/Modules).

Startup code is defined in `Artemis#start()`, and is automatically called when the engine is started.

The engine can be stopped by calling `Artemis#stop()` from anywhere in your code.

If you encounter any issues, feel free to contact me and I'll help you out as far as I can.

- Email: themrsung@gmail.com
- Discord: themrsung



