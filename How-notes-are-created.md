# Generative Music Engine: Architecture and Theory

This document outlines the architecture of a generative music system. The process is rule-based, prioritizing harmony, then rhythm, and finally pitch, with each stage using probability and scoring to make decisions.

## 1. Scale and Root

A random scale is selected from SuperCollider's 108 built-in scales and placed on a random root note. The `theory/scale-context.js` module determines the note names.

For Partch just-intonation scales, the root note isn't always the most consonant note. In these cases, the system picks the note most consonant with the rest of the scale as the tonic.

## 2. Harmony (One Chord per Bar)

Chord generation is handled by `theory/chords.js`.

*   **Chord Construction:** A chord is built on each scale note. In 7-note scales, it uses the usual stacked thirds. In other scales, it picks whichever notes sound most like a third and a fifth.
*   **Progression:** The progression starts on the tonic. Subsequent chords are weighted by the root movement: up a 4th or 5th is most likely, followed by ♭VII, ♭VI, vi, ♭III, and so on. Chords with a weak fifth or third are less likely to be chosen.
*   **Repeats:** A 4-bar phrase repeats for longer patterns. Half the time, the last bar changes, acting like a turnaround.

## 3. Rhythm Comes Before Pitch

Rhythm generation is managed by `sequencer/rhythm.js`.

Each lane is assigned either a world rhythm from the Coypu library (e.g., clave, tresillo, bembé) or a random rhythm where each step fires with a set probability. The "Rhythm source" slider determines which option is more likely.

## 4. Pitch: The Melody Brain

The core melody logic lives in `sequencer/melody.js`, specifically the `noteWeights` function. For each note, every scale pitch in the lane's range is scored by multiplying the following factors:

| Factor | What It Does |
| :--- | :--- |
| **Consonance with the chord** | A curve with peaks at pure intervals (fifth, thirds, fourth, etc.), so it also works for quarter tones and just intonation. Chord tones get a bonus. |
| **Beat strength** | On strong beats, consonance counts more. Off-beats allow passing notes. |
| **Against the other lanes** | The bass is generated first. The mid lane is scored against the bass, and the lead against both. The lead avoids doubling the mid. |
| **Melodic motion** | Steps are preferred, and big leaps fade out. After a leap, it prefers stepping back the other way (classic leap recovery). Repeated notes are penalized. |
| **Bass rules** | The bass likes repeats, octaves, 4ths, and 5ths. It lands on the chord root at the start of each bar 85% of the time. |
| **Up/down forms** | Scales with a different descending form (like melodic minor) only use the right notes in each direction. |
| **Register** | A bell curve keeps each voice near its center: bass low, mid around B3, lead around C♯5. |
| **Loop closure** | The last note is chosen to lead smoothly back to the first. |
| **Lanes of different lengths** | If a 13-step lane hears the same step over several chords, the note has to fit all of them. One bad clash pulls its score down. |

The scores are then sharpened (raised to a power so strong candidates win more often), and one pitch is drawn.

## 5. Durations

A note is usually held until the next one, up to a limit per voice. Occasionally, it gets a long note, which is more likely on strong beats. The gate decides how much of each length actually sounds.

## Summary

In short, this system is close to a light version of rule-based counterpoint (species counterpoint, done with probabilities): harmony first, then rhythm, then the bass, then the voices above it. Each voice is scored by consonance, voice leading, and register before a random pick is made.