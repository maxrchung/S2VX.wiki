```csharp
class HoldNote {
    Score Score = new(HitTime, EndTime);

    void OnPress() {
        Score.Press(Time.Current);
    }

    void OnRelease() {
        Score.Release(Time.Current);
    }
}


class Score {
    [Resolved]
    ScoreInfo Info;

    [Resolved]
    Cursor Cursor;

    HitSound Hit;
    HitSound Miss;

    List<ScoreUnits> Units;

    void Press() {
        if ()
    }

    void Release() {

    }
}

class HitScoreUnit {
    bool Press() {

    }
}

class HoldScoreUnit {
    bool Press() {

    }

    bool Release() {

    }
}
```