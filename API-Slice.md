## Slice

Represents a Slice in a [[File|API-File]]. 

Note that Aseprite currently doesn't support animating Slices, but when that is supported, this part of the API would probably change accordingly (where Slices might be part of an [[Animation|API-Animation]], for example).

- `Name` - string

The name of the Slice. Defaults to "Slice" in Aseprite.

- `Data` - string

The user data associated with the Slice. An empty string if you don't put anything in there in Aseprite.

- `X`, `Y`, `W`, `H` - int32

The X, Y, width, and height values for the slice.

- `StartingFrame` - int32

The starting frame that the Slice appears on.