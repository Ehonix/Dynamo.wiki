# Dynamo
**Dynamo** is the interface to all of its functionality and is cloned to **ReplicatedStorage** on plugin initialization.  When using **Dynamo**, require this module and nothing else when creating your game.
## Properties
### _String_ : Dynamo.Version
The current version of **Dynamo**.
### _Animation_ : Dynamo.Animation
Creates animations to play properties.
### _Property_ : Dynamo.Property
Creates properties that run on keyframes.
### _Keyframe_ : Dynamo.Keyframe
Creates keyframes that contains information about its **Interpolation**, start time, end time, ease, and **CFrame** behaviors.
### _Interpolation_ : Dynamo.Interpolation
Creates Interpolations that contains values used for creating Bezier paths from two to any amount of values.
# Animation
## Constructors
### _Animation_ : Animation.new(_Table_ : Properties, _Boolean_ : Looped)
Creates an animation with properties and looped
## Properties
### _Table_ : Animation.Properties
### _Boolean_ : Animation.Looped
### _Enum_ : Animation.PlaybackState
### _BindableEvent_ : Animation.Completed
## Functions
### _void_ : Animation:Play()
### _void_ : Animation:Pause()
### _void_ : Animation:Cancel()
### _void_ : Animation:ResetProperties()
# Property
## Constructors
### _Property_ : Property.new(_Instance_ : instance, _String_ : propertyName, _Table_ : keyframes, _Boolean_ : looped)
## Properties
### _Table_ : Property.Keyframes
### _Number_ : Property.Length
### _Instance_ : Property.Instance
### _String_ : Property.PropertyName
### _Type_ : Property.PropertyType
### _BindableEvent_ : Property.Completed
### _Enum_ : Property.PlaybackState
### _Number_ : Property.Time
### _Boolean_ : Property.Looped
## Functions
### _void_ : Property:Reset()
### _void_ : Property:Step(_Number_ : step)
### _Table_ : Property:GetObjectSpaces()
# Keyframe
## Constructors
### _Keyframe_ : Keyframe.new(_Interpolation_ : interpolation, _Number_ : startTime, _Number_ : endTime, _Enum_ : easingStyle, _Enum_ : easingDirection, _Boolean_ : carryChildren, _Boolean_ : useParentSpace)
## Properties
### _BindableEvent_ : Keyframe.Completed
### _Enum_ : Keyframe.EasingStyle
### _Enum_ : Keyframe.EasingDirection
### _Number_ : Keyframe.StartTime
### _Number_ : Keyframe.EndTime
### _Interpolation_ : Keyframe.Interpolation
### _Number_ : Keyframe.Duration
### _Boolean_ : Keyframe.CarryChildren
### _Boolean_ : Keyframe.UseParentSpace
### _Boolean_ : Keyframe.Passed
# Interpolation
## Constructors
### _Interpolation_ : Interpolation.new(_Table_ : values, _Boolean_ : fixed)
## Properties
### _Table_ : Interpolation.Values
### _Boolean_ : Interpolation.Fixed
### _Type_ : Interpolation.Type
### _Function_ : Interpolation.Dist
### _Number_ : Interpolation.Length
### _Table_ : Interpolation.Ranges
### _Table_ : Interpolation.Sums
### _Function_ : Interpolation.Lerp
## Functions
### _Variant_ : Interpolation:Interpolate(_Number_ : alpha, _Boolean_ : overrideFixed)
### _Number_, _Table_, _Table_ : Interpolation:GetLength(_Number_ n)