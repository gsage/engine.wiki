# Engine v2 Roadmap ✅ 

### Level loading

New game starts with parsing initial save template.

Save procedure should do the following:

1. Save player entity fully.
1. Additionally save player entity location and flags of quest system.
1. Save all entities in the current location.

Save should contain:

```json
{
   "index":
   {
      "location_name":
      ["entity_file_path"]
   },
   "id": "player",
}
```
#### Requirements

1. All single instance entities should be stored in the indexed archive. (singe instance means that entity created only once, and once dead, should remain dead). Also every entity description should be stored in the separate file.
1. Drop should be calculated randomly at the template parsing phase.
1. Archive should have index of entities for each location.

### Camera management

#### Requirements

1. Entity should have property: camera target.
1. Scene builder should create camera, using setting from the parsed level description and create controller for it.

### Input

#### Event flow

1. MouseDown event goes to ogre renderer.
1. Ogre renderer gets currently active camera and does raycast with it, then fires event through engine:
  1. If object, that was hit by raycast is dynamic, fire dynamic object click event with the according entity.
  1. If object is static, fire ground click with according ray cast intersection position.
1. Movement system gets event, then iterates over all components and sets destination.

So component should have some flag: isControlled.

# Engine v4 Roadmap

### Epics

* :small_blue_diamond: Multithreading support
* :small_blue_diamond: Networking support
* :small_blue_diamond: Physics support

### Multithreading Support

#### Requirements

1. All systems should be easily synchronizable between each other.
1. Render system should be executed in the separate thread.

### Networking Support

TODO