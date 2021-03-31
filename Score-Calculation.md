# Hold note calculation

Key presses outside of the MissThreshold (too early) will be ignored. At this time there is no indication to the user that this has happened.
An early release will be penalized, but a late release will not.

Note that in the diagram below, the "Release" referred to in the penalty descriptions applies only to Releases in the "During" state. 

![image](https://user-images.githubusercontent.com/12549910/109913187-559e2980-7c62-11eb-960d-c4f1ce4bd09e.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6098998/hold_note_scoring.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Score Window

![image](https://user-images.githubusercontent.com/12549910/113089840-582a6b00-919d-11eb-82c0-fa9ab7c10616.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6233736/score_window.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Pseudo code developer notes

```
Score calculation with the score window
Coloring the cursor
Hit sounds

ScoreInfo = ScoreProcessor?
Drawable of ScoreInfo that shows score, following osu!

class Notes {
    [Cached]
    ScoreProcessor Processor;
    
    List<Notes> Notes;

    void Update() {
        for note in Notes {
            note.UpdateNote();
        }
    }
}


// Focus on color and position
class Note { 
    [Resolved]
    ScoreProcessor Processor;
    
    // Flags for keep tracking if score was processed
    // Note will set the flags
    // Processor will check the flags
    isProcessed

    void OnPress() {
        Processor.Process(this);
        remove note
    }

    void UpdateNote() {
        Update color   
        Update position

        if note is after end (HitTime + FadeOutTime)
            Processor.Process(this);
            remove note
    }
}

// Calculate score, update the cursor, play hit sound
class ScoreProcessor : Drawable {
    [Resolved]
    Cursor

    [Resolved]
    ScoreInfo

    [Resolved]
    AudioManager

    const ScoreWindow { get; set; } // Set by command
    const MissThreshold = ScoreWindow / 2

    void Process(Note) {
        if (Note.isProcessed) return;

        if within score window
            calculate score from Note's hit time
            update score info

            color cursor depending on window divisions

            if at miss division
                play miss
            else
                play hit
    }

    // Basically move UpdateScore here
    void Process(HoldNote) {
        if before hold note hit time
            calculate score from Note's hit time
            update score info

            color cursor depending on window divisions

            if at miss division
                play miss
            else
                play hit
    }
}


class HoldNote {
    [Resolved]
    ScoreProcessor Processor;

    public HoldNoteState State { get; private set; } = HoldNoteState.NotVisible;
    private Action LastAction { get; set; } = Action.None;
    private bool HasBeenPressedInHitWindow { get; set; } // If multiple presses come within HitWindow, we penalize only the first press
    private double LastReleaseDuringTime { get; set; }  // Holds the last time of a ReleaseDuring
    private bool EndTimeHasBeenScored { get; set; } // Process only first UpdateScore() called in VisibleAfter
    private double TotalScore { get; set; }
    private int InputsBeingHeld { get; set; }
    private bool IsBeingHeld() => InputsBeingHeld > 0;

    void OnPress() {
        Processor.Process(this);

        if within hold
            calculate score since hit time OR calculate score since last release


    }

    void OnRelease() {

    }

    void UpdateNote() {
        Update color   
        Update position

        if at end of hold
            play hit
            mark for deletion
    }
}
```