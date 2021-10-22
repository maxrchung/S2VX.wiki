# Hold Note Calculation

- As of 2021/08/11 we are adding logic where if the mouse is not at a hold note's end coordinates at the end time, then a Missthreshold score is added
- Key presses outside of the MissThreshold (too early) will be ignored. At this time there is no indication to the user that this has happened.
- An early release will be penalized, but a late release will not.
- In the diagram below, the "Release" referred to in the penalty descriptions applies only to Releases in the "During" state. 

![image](https://user-images.githubusercontent.com/12549910/109913187-559e2980-7c62-11eb-960d-c4f1ce4bd09e.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6098998/hold_note_scoring.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Score Window

PerfectThreshold = 30ms, HitThreshold = 100ms, MissThreshold = 200ms
![image](https://user-images.githubusercontent.com/12549910/113377662-cbf97e80-9329-11eb-8fa6-d945c63aa43d.png)

[Click to download this image as an Excalidraw json](https://github.com/maxrchung/S2VX/files/6247547/score_window.txt) (Rename extension to .excalidraw to import to [Excalidraw](https://excalidraw.com/) for editing)

# Score Grade Calculation

| Accuracy (Perfect Scores / Total Scores) | Full Combo | Grade |
|------------------------------------------|------------|-------|
| 100%                                     | Yes        | S2    |
| 100%                                     | No         | A     |
| >=95%                                    | Yes        | S     |
| >=95%                                    | No         | A     |
| >=90%                                    | -          | A     |
| >=80%                                    | -          | B     |
| >=70%                                    | -          | C     |
| >=60%                                    | -          | D     |
| >=50%                                    | -          | E     |
| <50%                                     | -          | F     |