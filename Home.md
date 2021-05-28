Welcome to the projectx wiki!

# Unidirectional Dataflow

I really like the unidirectional data flow made popular by react/redux and elm. While this can work very well in an evented browser DOM I wonder if a similar approach can be used for this game. Thinking about things in detail I would picture a system that could work in the following way.

All game state is held in one single state object defined by a struct. This state object is immutable and gets passed to each view of the game. The views of the game read the parts of the state object they would get passed to on each draw call. This would provide a single Draw interface across the whole application. Something like

 ```c++
class View {
    virtual void Draw(const State& state) = 0;
}
```

The state can only be updated by the reducer(s). A reducer takes in a state object, makes changes and then returns a modified version of that object. This state change would be defined by action. Each time a controller of the game needs to change the game state it would "dispatch" an action to the reducer making that change. These controller methods would read the polled events that would be coming from SFML.

```c++
class Controller {
    void HandleEvents(sf::Event event) {
        this.reducer.Dispatch(new Action());
    } 
}

class Reducer {
    void Dispatch(Action& action) {
        if (action.type == PlayerMovement) {
            state.players[0].SetVelocity(new sf::Vector2i(x, y));
        }
    }
}

Reducer r = new Reducer();

std::for_each(controllers.begin(), controllers.end(), [Reducer& r](Controller& controller) { 
    controller.HandleEvent(r.GetState()) 
})

```

## Issues With this Approach

1. This data flow is born from the DOM which has a different event model to SFML. Does the polling style model of SFML differ too much from a more callback-based approach that is used in JavaScript?

2. The DOM and by extension the JSVM used in node and the browsers is a single-threaded model however this game will most likely be using threading to separate the rendering from the game logic. How do we deal with the state at this point? We will have to share it across two threads. I don't know enough about async c++ but I would assume that all state updates would be made on one thread whereas rendering would all be done from a different thread.