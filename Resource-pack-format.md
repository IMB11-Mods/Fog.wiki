## Fog definitions

Fog definitions are specified per-biome or per-structure.  
`/assets/{namespace}/fog_definitions/{type}/{identifier}.json`
- `{type}` is the type of object the fog definition should be applied to
  - `biome`
  - `structure`
- `{namespace}` is the namespace of the object the fog definition should be applied to
  - E.x. `minecraft`
- `{identifier}` is the identifier of the object the fog definition should be applied to
  - E.x. `forest`

Fog definitions can also be specified per-tag.  
`/assets/{namespace}/fog_definitions/tag/{type}/{identifier}.json`
- `{type}` is the type of object the fog definition should be applied to
  - `biome`
  - `structure`
- `{namespace}` is the namespace of the object the fog definition should be applied to
  - E.x. `minecraft`
- `{identifier}` is the identifier of the object the fog definition should be applied to
  - E.x. `is_overworld`

Fog definitions will automatically be registered on resource reload.  
Fog definitions can be hot-reloaded using `F3+T`.

## Example

See the [default built-in resource pack](https://github.com/IMB11/Fog/tree/master/src/main/resources/assets) for an example of the resource pack format.
