# JacobsPiano

Play a bass line on your laptop keyboard, pick the chords that go on top, then play it all live at any tempo.

![JacobsPiano](screenshot.png)

## How it works

```mermaid
flowchart LR
    A["1. Play a bass line<br/>G - C - D"] --> B["2. Pick a chord for each note<br/>green fits, yellow is tense"]
    B --> C["3. Play it live<br/>any order, any tempo"]
```

### Picking chords

Go off course on purpose, and the next note shows you how to get back.

```mermaid
flowchart LR
    G["Bass G<br/>G major"] --> C1["Bass C<br/>C major<br/>fits"]
    G --> C2["Bass C<br/>C augmented<br/>tense"]
    C1 --> D["Bass D<br/>D major"]
    C2 -->|"resolves"| D
    classDef fits fill:#1e3a2b,stroke:#63c98b,color:#ffffff
    classDef tense fill:#3b321b,stroke:#e6b94a,color:#ffffff
    class G,C1,D fits
    class C2 tense
```

### Playing

```
 black keys   Q  W  E  R  T  Y  U  I  O  P  [  ]
 bass notes    A  S  D  F  G  H  J  K  L  ;  '
 chords         Z  X  C  V  B  N  M  ,  .  /
                        [ SPACE ]
```

- **Space** plays the chord that goes with the bass note you're on.
- **Bottom row** plays any chord you picked, over any bass note. The blue keycaps show which letter is which. If a chord has two, the left one plays it lower.

| Key | Does |
|---|---|
| `Enter` | Record bass, press again to lock it in |
| `←` `→` | Slide your hands along the piano |
| `1` | Loop your bass line |
| `2` | Arpeggio on or off (hold a chord to hear it) |
| `3` | Repeat bass on or off (hold a bass note to hear it) |
| `Esc` | Back to the first note |
| `Cmd+Z` | Undo |

Changed your mind about a note? **✕** removes it, and **+** between two notes adds one right there.

**Settings** (top right) has one tempo for the loop, repeating bass and arpeggio, plus levels, sustain, tone and arpeggio pattern.

## Run it

Download this repo (**Code → Download ZIP**), unzip it, and open `index.html` in Chrome. Nothing to install, and it works offline.

## Credits

Piano recordings: [Salamander Grand Piano](https://sfzinstruments.github.io/pianos/salamander) by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), using the MP3 versions from [Tone.js](https://github.com/Tonejs/audio).
