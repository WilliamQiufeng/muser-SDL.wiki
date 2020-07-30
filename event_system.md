# Muser SDL Event System

> A design is needed for the future event system, so this document was made for the plan.

- [Muser SDL Event System](#muser-sdl-event-system)
  - [Basics](#basics)
    - [Naming](#naming)
    - [Structure](#structure)
    - [Event](#event)
    - [Controllers](#controllers)
      - [Generic controller](#generic-controller)
      - [Main controller](#main-controller)

## Basics

Event system is going to play a very important role in the muser's future development.  
As planned, the system is **asynchronous**, and should be separated into `3` threads when running.  

### Naming

**Note** that the naming style follows [Google Naming Style Guide](https://google.github.io/styleguide/cppguide.html#Naming), and the coding style is derived from [Google Style Guide](https://google.github.io/styleguide/cppguide.html)

### Structure

+ **Key input thread**: receives key input
+ **Game events thread**: triggers inserted by gameplay
+ **Main controller thread**: controls the above two threads

**Workflow**: The **main controller thread** first got called up and wakes the **key input thread**. After the key inputs were read the **main controller thread** will wake **game events thread** and the key inputs are to be stored and passed to **game events thread** as a parameter.

**Unconfirmed**: It is unsure that the game's `update` and `draw` functions should be included in the event system. They should be in *main controller thread* if confirmed to be included.

### Event

**Event classes** should define what a particular thread the specified event should be classed in. This should be defined as `enum class`, as it is constant and there should not exist a new class other than built-in definition.  
```c++
enum class EventClass {
    kMainController,
    kGameEvent,
    kKeyInput
}
```

**Event types** is more specific than **event classes** - It specifies the type of the event so that it will be called in a particular time, in order. **Event types** (built-in) should be defined as enum:  
```c++
enum class EventType {
    kUnknown = -1, // explicit -1 mark
    kGetKeysPressed,
    kKeyPressed,
    kTriggerNoteInRange,
    kBlahBlahBlah
};
```
**Base Event** should be in this form ***(pseudo code, not tested)***:  
```c++
/**
 * @brief The base event class
 * @tparam ec EventClass
 * @tparam et EventType
 * @tparam ret_type return type of call function
 * @tparam ...args_types arg types of call function
 */
template <EventClass ec, EventType et, typename ret_type, typename ...args_types>
class Event {
    // Data that might be used by derived event classes
    void* data = nullptr;
    /**
     * @brief the function to be called by the event system.
     * @param args arguments to be passed in
     * @returns ret_type result to be passed back to the event system
     */
    virtual ret_type Call(args_types&&... args) {
        // It is not supposed to be called here, 
        // but in case this function wasn't
        // overriden, we should throw an error here.
        throw std::runtime_error("Unoverridden event call");
    };
public:
    // Class of the event
    static constexpr EventClass kEventClass = ec;
    // Type of the event
    static constexpr EventType kType = et;
};
```

**Events** should be defined as a derived class from class **Event**. For example we are defining the event to read user input keys:  
```c++
class KeyEvent : Event<EventClass::kKeyInput, EventClass::kGetKeysPressed, std::vector<SDL_Keycode> > {
    // In this case, we don't need void* data, so we shouldn't redeclare / redefine it.
    std::vector<SDL_Keycode> Call() override {
        std::vector<SDL_Keycode> ret;
        while (SDL_PollEvent(&e)) {
            if (e.type == SDL_KEYDOWN) {
                ret.push_back(e.key.keysym.sym);
            }
        }
        return ret;
    }
}
```

### Controllers

A **Controller** is an object derived by class **Controller**, which contains a set of events, controls and calls specific events on a particular time.

Those calls on events should be **passive**, which means that only events that match a specific condition may get called.

#### Generic controller

A base **controller** class should contain an `std::list<Event*>`, which contains `Event`s controlled by the `Controller`, and, a `call` function, to call all the `Event`s. The `call` function should be called in `MainController::call` and `MainController::call` should eventually be called in the game loop.

```c++
class Controller {
    std::list<Event*> events;
    virtual void Call() {
        throw std::runtime_error("Unoverridden virtual function 'Call' called");
    };
}
```

#### Main controller

The **main controller** should have 2 events as default in `events` member, which is the other two types of controller.