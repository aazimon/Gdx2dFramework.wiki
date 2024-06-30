# Effect
Effects are changes to an Animation (and Motion), such as Color or Translucency changes. Effects are meant to be changes over time. If you just want to change a color once, then call the setColor() method. Motion class passes the Effect to all its Animations, making the same object in each Animation. An Animation can have multiple Effects, and they are applied to the Animation in the order in which they were added.
During the update() method, all the effects are triggered and applied to the Animation. In the BaseAnimation, the update method will call the effects updateAnimation() and set values in the Animation based on the Effect, such as the color.

# Effect classes
## BaseEffect
This has common attributes, including currentDuration, currentTime, currentIndex and a List of durations. It has an isDone() method for when the list of durations have been completed and a baseReset() to set times and durations back to zero
## ColorCycleEffect
This class is for cycling through a list of colors for this list of durations. This does not transition between the colors.
## TranslucencyEffect
This class is for cycling through different translucency levels for the list of durations.