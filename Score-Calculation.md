## Hold note calculation
Implementation details: For every time UpdateNote gets called, I will check if you're holding and hovering the note. If true and you're in VisibleBefore or VisibleAfter, the score will increase. If false and you're in During, the score will increase.

![](https://user-images.githubusercontent.com/12549910/102308963-99fc1200-3f1c-11eb-9c61-a80798fcd9ba.png)