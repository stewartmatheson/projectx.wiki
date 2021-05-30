Welcome to the ProjectX wiki!

# Component Overview

I really like the unidirectional data flow made popular by react/redux and elm. While this can work very well in an event-driven browser DOM I wonder if a similar approach can be used for this game. Braking down a system into the three actions that have been identified I'm thinking the following:

## Scene
Each scene will maintain it's own state object as well as the reducers, controllers and views. Scenes will also own all of the expensive graphics objects such as textures and render textures. A scene will construct these as well as remove them from memory when it's done. Each of the scenes components will get passed references to these larger objects as required. Any smaller classes such as vectors and sprites can be held in other places such as the state or as members of the view classes. A scene will be large and the game will most likley show a loading screen when moving between scenes. The following is an example of the house scene.

```c++
class HouseScene {
private:
    std::vector<Controller> controllers;
    std::vector<View> views;
    State state;
    Reducer reducer;

    SpriteSheet tile_map;
    SpriteSheet entity_map;

    sf::RenderTexture house_render_texture;

    
public:

    HouseScene() {
        // populate controllers, populate views, init state, load sprite sheets, setup reducer
    }

    void HandleInput(sf::Event event) {
        std::for_each(controllers.begin(), controllers.end(), [Reducer& r](Controller& controller) { 
            controller.HandleInput(reducer.GetState()) 
        })
    }

    void Update() {
        std::for_each(controllers.begin(), controllers.end(), [Reducer& r](Controller& controller) { 
            controller.Update(reducer.GetState()) 
        })
    }

    void Draw() {
        std::for_each(views.begin(), views.end(), [State& state](View& view) { 
            view.Draw(state); 
        });
    }

}
```

Given this game is being built against SFML there are a few library classes that we use. Each library class will need to be stored in a different way depending on what their role is. The folling is a break down of each SFML class that is being used currently by the project as well as the design considerations made for their useage within this programming model.

### sf::View
The SFML view class is used to define the scrolling camera. An instance of this class will need to be held in the state object for each view required. As of version SFML 2.5.1 there is no dynamic memory used by the SFML view class. It should be safe to be kept in state.

### sf::RenderTexture
RenderTexture should belong to the scene as there is dynamic memory being allocated which could be quite big depending on how big the drawable texture is. Any views needing to render a texture should have that texture passed in as a refernece.

### sf::Texture
sf::Texture will need to live outside any views as well as outside the state. It should belong to the whole scene object. As is the case with render texture a texture object should only be setup once at the start of the scene and passed by refernece to any view that needs it.

### sf::Sprite
Currently there are places where `sf::Sprite` is constructed in a view's draw call. Reading the SFML documentation suggests that sprites are light weight and can be constructed in this way. This is due to the fact they do not contain large sets of pixel data. This is confirmed by the following thred in the SFML forums where some one asked this exact same question. https://en.sfml-dev.org/forums/index.php?topic=22076.0

## State
A state is mapped to each scene in the game. Each scene will have it's own unique state struct that only it can access. Note that at the time of this writing there is no concept of a game scene in any of the code base. The following is an example of two such state structs. Note they have sfml views and could also contain sprites as these are considered light weight objects and can be created in line on the stack.

```c++
strcut TitleMenuState {
    std::vector<MenuOption> menu_options;
}

strcut HouseSceneState {
    std::vector<TileLayer> tile_layers; // <-- From Map class
    std::vector<Entity> entities; // <-- From Map class

    sf::Vector2f current_mouse_grid_position;
    sf::View house_view;

    bool editor_panning;
    bool editor_enabled;

}
```

## HandleInput
Handling input represents a state change. The state can only be updated by the reducer(s). A reducer takes in a state object, makes changes, and then returns a modified version of that object. This state change would be defined by an action which in turn is created by a controller. Each time a controller of the game needs to change the game state it would "dispatch" an action to the reducer making that change. These controller methods would read the polled events that would be coming from SFML.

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
```

## Update
Under this programming model, the update would be handled by actions. The sole purpose of an action is to chage the game state in some way.  Dispatching actions should always be handed to controllers, not Views.  There are some cases where state is held in SFML classes. These classes will need to be mapped somehow within the state object. Care will have to be taken around these classes as we should not ever need to reassign, only update and perhaps reset values within the given state.


## Views
The views of the game read the parts of the state object they would get passed to on each draw call. Each vview class needs to implement a single Draw method that accepts the current state object as a const. Something like the following interface would represent a draw call. Note under this system each view would somehow either need to own its asset resources or get constructed with references to any required resources. This should be constructed in the scene.

```c++
class View {
    // not sure if this method can be marked const.
    virtual void Draw(const State& state) const = 0;
}

class EntityView {
    std::vector<Animation> animations; // <-- Currently these are set in main.cpp
}

class TilePaletteView {

}

class HouseSceneView {

}

```

## Controllers

Controllers are responsible for updating entities within the game. Controllers can be used to read input from the player as well as controlling any AI that is running within the game. All controllers in addition to having a handle input they will also define an update. When handle input is called a controller would read the `sf::Event` and dispatch any required actions, in the case of an AI controller it's `Update` method would be called in order to update any AI movments in the game such as enemies.

Under this model it's possbile to reason about each update cycle has reading the player input, updating state, calling the controller `Update` and updating state again and then render. The following is an example of how a controller might work.

```c++
class EditorController() {
    EditorController(SpriteSheet& tile_map) : tile_map(tile_map) {}
    void HandleEvents (sf::Event event) {

        ...
        current_mouse_grid_position.x = floor(current_target_coords.x / tile_map.GetSpriteSize());
        current_mouse_grid_position.y = floor(current_target_coords.y / tile_map.GetSpriteSize());
        ...

    }

    void Update() {
        // In the case of the editor this would be a noop
    }
}

class GhostController() {
    EditorController(SpriteSheet& tile_map) : tile_map(tile_map) {}
    void HandleEvents (sf::Event event, State& state) {
        // noop unless we have player 2 somehow assuming the role of a ghost which is not in scope
    }

    void Update(State& state) {
        Decision d = ai.ProcessDecisionTree(state)
        reducer.dispatch(new UpdateGhostActionBasedOnAIDecision(d));
    }
}
```

## Issues and Questions

1. This data flow is born from the DOM which has a different event model to SFML. Does the polling style model of SFML differ too much from a more callback-based approach that is used in JavaScript?

2. The DOM and by extension the JSVM used in node and the browsers is a single-threaded model however this game will most likely be using threading to separate the rendering from the game logic. How do we deal with the state at this point? We will have to share it across two threads. I don't know enough about async c++ but I would assume that all state updates would be made on one thread whereas rendering would all be done from a different thread.

3. How do we setup our different controllers? Do we have one for each event type? One for each event? One for each scene? One for each entity? 
