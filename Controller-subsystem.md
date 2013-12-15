The controller subsystem of Performous is responsible for mapping events from different types of input devices - joysticks, keyboard, MIDI drums - into a format that abstracts the actual source and allows for easier implementation of input handling in other parts of Performous. The controller subsystem lives in the input:: namespace so it is easy to see when it is being used.

This page is an attempt to document some of its internal behavior (which is highly complex) so as to allow other developers than myself grasp it, develop it or to make efficient use of it.

## Concepts

**SourceId** is an identifier that uniquely identifies one hardware device, such as the keyboard, or one particular joystick. It can compared with other SourceIds and it will tell what kind of hardware you are dealing with. Other than that, it isn't of much use. E.g. it cannot tell if it is a guitar or a drum controllers.

**HWButton** is what it says, just a hardware button number with no meaning if you don't know how to map it.

**Button** uniquely identifies a particular button on some device (not unique across different devices). Possible id values are generated with macros from controllers-buttons.ii include file and they have useful meanings such as "GENERIC_UP" or "GUITAR_RED".

**Event** the main type of input event, contains very detailed info on any type of user input. Does not do auto-repeat, but gives abstraction and type detection of guitars and other types of devices. Emitted for key press, release or any other change of state (e.g. whammy bar).

**NavButton** is a simple generic value describing a menu/navigational key (e.g. NAV_UP).

**NavMenu** is closely related to NavButton but it abstracts the vertical and horizontal direction into primary axis (A) and secondary axis (B) menu navigation. This is used e.g. to allow guitar (vertical pick) to navigate menus where horizontal direction is required (song browser).

**NavEvent** is a menu navigation event, generalized for all controller type so that the user doesn't need to know about controllers. Used in menus when controller type is not significant (such info is not available). Provides auto-repeat for NavButton enum values that follow NAV_REPEAT. Not emitted for key release.

## Receiving Events

In order to receive Events, a Device needs to be registered. Whenever a hardware event is received and detected by the controller subsystem internals, the device gets added to a list called "orphans". Once there, it may be registered for receiving events by calling Controllers::registerDevice(SourceId). Listen to NavEvents for SourceIds. The Device will be automatically disposed of when the associated DevicePtr smart pointer goes out of scope. This happens when the player "dies" due to inactivity or when the song ends.

Events may be disabled globally via Controllers::enableEvents(bool), in which case no devices get added to orphans and no events are queued until after re-enabled. This avoids infinitely growing orphan list and event queues when you don't plan to register any instruments. When event processing is on, all received events are queued no matter if the device is in orphans or actually in use.

## Receiving NavEvents

This is simple, just call Controllers::getNav(). However, notice that this is called only by the main loop which then delivers the events to active screen's manageEvent function, so most likely you should never call that function directly.

NavEvents are always enabled, even when the device is registered or when events are disabled.

## Hardware backends

Each type of hardware - currently keyboard, joystick and MIDI - requires its own class that is inherited form input::Hardware. There are two ways that events may be processed with this API via the process functions. One is for receiving SDL_Events and converting them into input::Events (one to one conversion). The other is one that simply returns an Event, assuming that you receive them internally from some source other than SDL (currently used for MIDI). Either way, the process function should return true if an Event was produced and false otherwise (unsupported SDL event or no more events to emit).

The Event structure should be filled with all the available information and even the timecode may be adjusted for lag compensation. Don't worry if buttons or some other information is lacking as it will be filled in by the keymapping system. The only mandatory fields are SourceId(SOURCETYPE_YOURS, value1, value2), where the values make it unique across your backend, HWButton (for key mapping) and value (0.0 for key release, 1.0 for key press, other values for anything in between).

When new types are added, they need to to globally constructed and this is what the constructKeyboard() and other such functions are for.

Notice that new hardware backends are NOT needed for implementing new controller types on existing hardware APIs.

## Keyboard instruments

Guitar, drums and dance can be played on PC keyboard. This is a bit problematic because they share same keys that are used for other functions such as navigation and typing. Thus, there is support for enabling and disabling keyboard instruments globally only when needed. Enabling/disabling events globally also sets this alike.

## Key mapping

Most of the mappings are already implemented via controllers.xml, using names from controllers-buttons.ii. In case you are interested, the logic for this is in controllers.cc.
