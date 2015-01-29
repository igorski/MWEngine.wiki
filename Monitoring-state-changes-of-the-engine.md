This page concerns the monitoring of state messages of the audio engine. Additionally, it describes how to create and monitor your own messages in your custom application.

### Default notifications / notifications.h

Out of the box, the MWEngine broadcasts several default messages, their definition resides in _definitions/notifications.h_. The contents of the enum are :+1: 

    enum ids {
        SEQUENCER_POSITION_UPDATED,
        SEQUENCER_TEMPO_UPDATED,
        RECORDING_STATE_UPDATED,
        BOUNCE_COMPLETE,
        ERROR_HARDWARE_UNAVAILABLE
    };

In other words: by default the engine will broadcast messages stating the tempo or position of the sequencer have changed, changes in recording / bounce states, and an error when the OpenSL layer failed to connect to the Android audio hardware.

Depending on the context in which you use the engine (solely from C++ or through JNI in Java), receiving these messages occurs in a different context, see the sections below.

As it is enumerated, it is *important* that your custom event-enums' index _starts where the Notifications enum stops_ to avoid sending conflicting messages !

## From C++ using Notifier / Observer

The engine uses a publish-subscribe pattern to transfer messages. A message consists basically of an integer value to act as its identifier (see enumeration _notifications.h_) and can optionally contain an integer value as the message data.

The same message id can be broadcast to multiple listeners, so you can easily separate concerns in your code by creating separate listeners for a single event.

### observer.h

A listener is known as an _Observer_, which is basically a custom class that extends from _observer.h_. An Observer has the following methods which must be extended in your inheriting class:

    void handleNotification( int aNotificationId );

Invoked by the Notifier whenever given message _aNotificationId_ has been broadcast. The Observer will _only receive notifications from notification identifiers it has subscribed to_ (see _notifier.h_). If it has subscribed to multiple notification identifiers, the body of the function can contain a switch statement to act according to the given notification identifier.

    void handleNotification( int aNotificationId, int aNotificationValue );

The same as above, only this notification has a data value represented by given _aNotificationValue_ (see _notifier.h_).

### notifier.h

The notifier is a namespace providing static methods to register and broadcast messages to registered Observers :

    void Notifier::registerObserver( int aNotificationId, Observer* aObserver );

Registers given _aObserver_ to receive broadcasts of messages with given identifier _aNotificationId_. This Observer will not receive any broadcasts from any other notification identifiers, _unless it is registered to listen to other specific identifiers_.

    void Notifier::unregisterObserver( int aNotificationId, Observer* aObserver );

Unregisters given _aObserver_ from receiving broadcasts of messages with given identifier _aNotificationId_.

    void Notifier::broadcast( int aNotificationId );

Broadcasts state message to all Observers that are registered to receive updates for given identifier _aNotificationId_.

    void Notifier::broadcast( int aNotificationId, int aNotificationValue );

The same as above, but additionally sends a data value _aNotificationValue_ to the registered Observers. You can use this value to create another level of possible states for the message (for instance to have _aNotificationId_ describe an error and _aNotificationValue_ describe _what type_ of error has occurred, etc.)
 
## From Java using NativeAudioRenderer.IObserver

