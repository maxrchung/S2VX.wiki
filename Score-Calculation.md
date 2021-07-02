# Hold Note Calculation

Key presses outside of the MissThreshold (too early) will be ignored. At this time there is no indication to the user that this has happened.
An early release will be penalized, but a late release will not.

Note that in the diagram below, the "Release" referred to in the penalty descriptions applies only to Releases in the "During" state. 

![image](https://user-images.githubusercontent.com/12549910/109913187-559e2980-7c62-11eb-960d-c4f1ce4bd09e.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6098998/hold_note_scoring.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Score Window

![image](https://user-images.githubusercontent.com/12549910/113377662-cbf97e80-9329-11eb-8fa6-d945c63aa43d.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6247547/score_window.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Score Grade Calculation

if (accuracy == 1 && isFullCombo) {
                Grade = "S";
                IsSquared = true;
            } else if (accuracy >= 0.95 && isFullCombo) {
                Grade = "S";
            } else if (accuracy >= 0.9) {
                Grade = "A";
            } else if (accuracy >= 0.8) {
                Grade = "B";
            } else if (accuracy >= 0.7) {
                Grade = "C";
            } else if (accuracy >= 0.6) {
                Grade = "D";
            } else if (accuracy >= 0.5) {
                Grade = "E";
            }

| Accuracy (Perfect Scores / Total Scores) | Full Combo | Grade |
|------------------------------------------|------------|-------|
| 100%                                     | Yes        | S2    |
| 100%                                     | No         | A     |
| >=95%                                    | Yes        | S     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=95%                                    | Yes or No  | A     |
| >=90%                                    | No         | A     |
| >=80%                                    | No         | A     |
| >=70%                                    | No         | A     |
| >=60%                                    | No         | A     |
| >=50%                                    | No         | A     |
| >=40%                                    | No         | A     |