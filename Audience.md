# WORK IN PROGRESS... COME BACK IN THE FUTURE :)

Audience is about an actor system for Android. What the hell is this? Well, it is an asynchronous model made famous by Erlang and then copied by Akka, amongst other implementations throughout History.

The basic idea is this: one actor can send a message to any other actor. To do that all that is needed are those actors references. So, in its most basic form it is:

``` java
actorRef.tell(message)
        .to(anotherReference);
```
This is not an attempt to fully provide all the features that Erlang has. This is a very minimalistic system aiming at providing an Android SPECIFIC implementation. So, no supervisors, code reload, PIDs and OTP. That is sad I know. But the goal is to have an easy asynchronous programming model that will include:

- Message passing through IO and UI threads

``` java
actorRef.tell(message)
        .onStage() // look ma, send this to UI
        .to(anotherReference);
```

- Configuration change safe (main goal here). Yes, fire a request, change your orientation as many times as you would want and have your response correctly delivered without extra efforts. 
- Convention over configuration where possible. No need to subscribe or unsubscribe on `Activity`s
- Bi-directional communication model. You always know who sent a message and can promptly reply to that specific sender. No need to pass instances down your stack.
- API 15+
- Based on Android's concurrent primitives (`Handler`s, `MessageQueue`s and the like).

Other features might be added like pub/sub.

# Actors? What the bloody hell?

As expected from Java, an Actor is an interface that has a single method: `void handleMessage(T message, ActorRef sender, ActorRef self)`. Here is an example:

``` java
public class HelloWorldActor implements Actor {

        @Override
        public void warmUp(ActorRef self) {
            self.passScript(RequestCall.class, new Script<RequestCall>() {
                  @Override
                  public void handleMessage(RequestCall call, ActorRef sender, ActorRef self) {
                      // do something
                  }
            });
        }
    }
```
Now you register your actor using the `Director` class:

``` java
Director.register(new HelloWorldActor());
```
Ok. To send a message to this actor, first you need a reference to an actor. You get this by calling `Director.actor(target)`. All Activities have actors created for them automatically, so we could use this:

```java
public class TestActivity extends AppCompatActivity {

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Director.actor(this) // Activity actor
                  .tell("Fulano")
                  .to(Director.actor(HelloWorldActor.class));
    }
}
```

See? No call to `.onStage()` means it will send this message in another thread. But how do we process the response? Easy! All actors may receive `Script`s. These are simple functional interfaces implementations. 
