# This document is WIP and I'll be filling it out as I go :smile: 


# Changes in SegsEngine since latest release:

- Codebase brought up to date with upstream 3.3 ( with some exceptions, mainly in parts that were removed/refactored )
- Introduced Entt ECS.
- - The Entt registries are split into multiple 'layers/parts' ( GameEntity/game registry, RenderingEntity/renderer registry )
- Each Object contains also a GameEntity
- Renderer objects are no longer generic `RID`s but system-specific `RenderingEntity`
- disabled WebRTC and WebSocket engine modules ( it's not very likely we'll need those )
- split up renderer implementation into components, so the source/header sizes are more manageable
- fix a few incorrectly named icons
- Removed almost all usages of list-like types from the renderer 
- Internal changes
  - Signal/slot connections no longer store binds arrays and `connect` no longer takes them as a parameter.
  - Add disconnect_all method that breaks all specific signal connections from this object to the target.
  - make `Object::free` into virtual public function, callable from scripts.
  - introduce `object_for_entity` helper that converts `GameEntity` into `Object *`
  - compacted data type layouts by reordering their members to reduce the amount of memory used to hold them.
  - 


## Things in progess
- [ ] Proper Game->Renderer synchronization points + worker thread/graph support using enkiTS
- [ ] Untangling Renderer entity interdependencies.

## Todo's
- [ ] remove occluder list from RasterizerCanvasLightOccluderInstanceComponent