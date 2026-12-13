The framework generally uses the LibGDX Sound and Music objects. The sound package provides a LibGDX Sound wrapper that randomly chooses among a set of sounds for each play or loop request.

# RandomSound
The RandomSound class implements the Sound interface. It contains a list of Sound objects and in the Loop method it will play a random sound when one finishes.

## Use

```java
RandomSound sound = new RandomSound();
sound.addSound(soundA);
sound.addSound(soundB);
long soundId = sound.play(0.8f, 1f, 0f);
sound.stop(soundId);
```

The wrapper delegates to one selected Sound per operation; manage the lifetime of the underlying Sound assets consistently with LibGDX resource ownership.
