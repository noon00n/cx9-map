# Mini map updates

Updates for the mini map of a car head unit launcher. The launcher looks here for a newer map and downloads it by itself.

- `latest.properties` says which version is the newest. Version 1 is built into the launcher, so it has no file here.
- `map-N.jar` is version N. The launcher only uses it if it is signed with the launcher's own key.

The files hold only the map's program. They have no streets, places or drives in them, and the launcher sends nothing here.

The map draws streets from [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org/), data from
[OpenStreetMap](https://www.openstreetmap.org/copyright).
