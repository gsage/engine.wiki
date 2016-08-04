## Technical Requirements

1. Editor should create game projects and have a wizard for it.
1. Implement custom camera for editor.
1. Switch between editing and playing modes, should support: play from start/pause/stop. Should remember the place where editor camera was left.
1. Access entities properties, build a connection between each prop and it's UI representation. Customize editor for different components.
1. Should handle selection in some way.
1. Draw move, rotation, scale controls.
1. Should Support background processing tasks like recast navigation map generation, static geometry baking, lightmaps baking.
1. Should have an editor for any type of built-in UI framework (Rocket rml is the first target).

:question: Investigate if it is better to use PyQT for editor. 

## Implementation

#### Editor should create game projects and have a wizard for creation

Whole game should be managed as a project. 
It means that there should be some kind of a sandbox for each game setup, which contains all maps, characters, templates, scripts, UI settings, etc.

Editor should take initial game config as an input for new project creation.

```json
{
  "dataManager":
  {
    "extension": "json",
    "charactersFolder": "../../resources/characters",
    "levelsFolder": "../../resources/levels",
    "savesFolder": "../../resources/templates"
  },
  "startupScript": "../../resources/scripts/start.lua",

  "plugins":
  [
    "PlugIns/Plugin_ParticleUniverseFactory"
  ],

  "render":
  {
    "pluginsFile": "../../resources/plugins.cfg",
    "configFile": "../../resources/ogreConfig.cfg",
    "resourcesFile": "../../resources/resources.cfg",

    "window":
    {
      "name": "Game",
      "width": 1280,
      "height": 800,
      "params":
      {
        "FSAA": 4,
        "displayFrequency": 50,
        "vsync": false
      }
    }
  }
}
```

This config should be packed into the game bundle.

:clipboard: Editor should be able to override render system settings.

:clipboard: Implement the wizard which has the following flow:

- Load initial game config template.
- If selected some project template:
   - Create all folders.
   - Put placeholder json locations/characters.
   - Put models for created initial project.
- If selected an empty project, do nothing, or just create folders.

Flow:

![](https://github.com/gsage/engine/blob/master/Docs/project_creaction.png)

:clipboard: Implement DataNode merge function.

:memo: It seems that it is better to unify start script for both game and editor.

:memo: There should be two types of the project: *debug* or *source* type, which contains all models and textures, stored in folders and location source files; and *release* version, that has all resources packed into archive, scenes, packed into static geometries, release binaries, libs and nothing superfluous. So when the user requests to bundle a release, he should get a *release* version, but for editing he should open *source* project.

[Game project structure description](game-project-structure)

#### Implement custom camera for editor

Unify camera creation flow with entity creation flow. Different camera controller types should be registered in the [OgreRenderSystem](RsageFacade/src/systems/OgreRenderSystem.cpp) class. Cameras should be configurable:
- make it possible to add all of them in some group.
- should have priority and area of use. 
- should provide a way to enable/disable it.

Camera json example

```json
{
  "root"
  {
    "children":
    [
      {
        "type": "fixedCamera",
        "group": "c1",
        "enabled": true,
        "area":
        {
          "topleft": "-1,0,1",
          "bottomright": "1,0,-1"
        }
      }
    ]
  }
}
```

##### Tasks

:clipboard: Move raycasting to the [OgreRenderSystem](RsageFacade/src/systems/OgreRenderSystem.cpp) or better to the separate class.

:clipboard: Track which camera is currently active.

:clipboard: Implement priority ranging of cameras.

:memo: It seems, that it is necessary to add new type of objects in the OgreObjectManager, which behave as singletons.

#### Switch between editing and playing modes, should support: play from start/pause/stop. Should remember the place where editor camera was left

Editor should always create it's own camera. In play mode it should be disabled and that's where priority setting comes to the stage: system should automatically fallback to the lower priority camera.

If there is no camera for the area, we should switch to the closest one.
We should track position of a player and select a cam depending on it, not on the position of editor camera.

:clipboard: Add ability to pause any engine system.

#### Access entities properties, build a connection between each prop and it's UI representation. Customize editor for different components

QT assumes MVC pattern usage.
It should be possible to move all panels inside the editor, like it is in visual studio, for example.
Editor should be able to go through the list of the entity components and build UI representation for it.

:clipboard: It will be necessary to create a uniform proxy class, that will provide a way to iterate all ISerializable class properties.

:clipboard: Implement a view for each component, that will get all props from the proxy to ISerializable, iterate through them and build
itself from subviews, e.g:

- vector3 type editor.
- color type editor.
- text type editor.
- rotation editor.

So the flow should be like:

- iterate through all components of the entity.
- create view from the view factory.
- set component as model of the view. Should be done using proxy. Proxy can be created once per each view.
- view builds itself from all properties.

View should be just stored in QML and factory will search for the corresponding QML file.
If there is no view found, default one should be used.

#### Handle selection

##### Tasks
:question: Figure out how to use outline shader and integrate it.

:clipboard: Add ability to set shader and material in the runtime.

#### Draw move, rotation, scale controls

:question: Investigate how it is done in Ogitor.

#### Support background processing tasks like recast navigation map generation, static geometry baking, lightmaps baking

Need to implement a system settings editor, it will contain all controls for tasks starting.

- [OgreRenderSystem](https://github.com/gsage/engine/blob/master/GsageFacade/src/systems/OgreRenderSystem.cpp) will have lightmaps and geometry baking tasks.
- [RecastMovementSystem](https://github.com/gsage/engine/blob/master/GsageFacade/src/systems/RecastMovementSystem.cpp) will have navmesh generation utilities.

All other system configs should be editable in this view as well.

##### Tasks
:clipboard: Implement/use existing implementation of thread pool to manage all tasks.

:clipboard: Create a panel that shows all tasks progress. 

:clipboard: Implement editor view factory and editor views for the systems.

#### Editor for any type of built-in UI framework

TODO