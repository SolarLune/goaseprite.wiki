## AsepriteFile

- `Update(float32 deltaTime)`

Steps the file forward in time, updating the currently playing animation (and also handling looping).

##### - Animations -

A small note on the concept of animations: Aseprite merges the concepts of animations and tags into one. A tag in Aseprite has a start, end, name, and play mode in Aseprite, and clicking within the tag and pressing Enter allows you to play back the frames within the tag for an animation. To match this, GoAseprite also converts all tags in the source Aseprite file to animations. Tags can also be checked for using the `...Tag` functions below.

- `Play(animName string)`

Queues playback of the specified animation (assuming it can be found).

- `GetAnimation(animName string)` - [[AsepriteAnimation|API-AsepriteAnimation]]

Returns a pointer to an AsepriteAnimation of the desired name. If it can't be found, it will return `nil`.

- `GetFrameXY()` - int32, int32

Returns the current frame's X and Y coordinates on the source sprite sheet for drawing the sprite.

- `IsPlaying(animName string)` - bool

Returns if the named animation is playing.

- `TouchingTag(tagName string)` - bool

Returns if the AsepriteFile's playback is touching a tag (animation) by the specified name.

- `TouchingTags()` - []string

Returns a list of tags the AsepriteFile is touching.

- `HitTag(tagName string)` - bool

Returns if the AsepriteFile's playback just touched a tag by the specified name.

- `HitTags()` - []string

Returns a list of tags the AsepriteFile just touched.

- `LeftTag(tagName string)` - bool

Returns if the AsepriteFile's playback just left a tag by the specified name.

- `LeftTags()` - []string

Returns a list of tags the AsepriteFile just left.

### Fields

- `ImagePath` - string

The path from the working directory to the associated image file for the Aseprite file.

- `FrameWidth` - int32

The width (in pixels) of each frame of each animation.

- `FrameHeight` - int32

The height (in pixels) of each frame of each animation.

- `Frames` - [][[AsepriteFrame|API-AsepriteFrame]]

An array of frames, corresponding to the source Aseprite file.

- `Animations` - [][[AsepriteAnimation|API-AsepriteAnimation]]

An array of animations from the source Aseprite file.

- `CurrentAnimation` - *[[AsepriteAnimation|API-AsepriteAnimation]]

A pointer to the currently playing animation.

- `CurrentFrame` - int32

The current frame of the currently playing animation.

- `PrevFrame` - int32

The previously playing frame.

- `PlaySpeed` - int32

The playback speed factor. Defaults to 1.0 (for 100% / 1x).

- `Playing` - bool

If the file is playing back or not. Defaults to true. When set to false, playback stops.