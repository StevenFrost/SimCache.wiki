SimCache utilizes an event dispatcher system that allows you to both _listen to_ (`RegisterEventListener`) and _fire_ (`FireEvent`) events.  Events are handled by dispatchers that are derived from `EventDispatcher`.  Currently we have one dispatcher implementation, `WASMEventDispatcher`, that utilizes the [Microsoft Flight Simulator WebAssembly Communication API](https://docs.flightsimulator.com/html/Programming_Tools/WASM/Communication_API/Communication_API.htm) (aka the MSFS "CommBus" API).

The `WASMEventDispatcher` is used to send messages back and forth between the SimCache module (C++/WASM) and the InGamePanels used by SimCache (JavaScript) based on predefined event structures.

## SimCache Dispatcher Events

Below is a table of events that are currently used by SimCache.

| Event Name | WASM Module Class Name | Description |
| --- | --- | --- |
| `SimCache.TrackerLoadedEvent` | `TrackerLoadedEvent` | Fired by InGamePanel upon initialization |
| `SimCache.CacheFoundEvent` | n/a (not yet implemented) | Listened for by InGamePanel to display success state and automatically close panel |
| `SimCache.TrackedCacheDataUpdatedEvent` | n/a (not yet implemented) | Listened for by InGamePanel to update cache title and current range to cache |