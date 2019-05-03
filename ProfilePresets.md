## GeneralProfile Preset

A general preset was also developed. It includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Hello                | \[1.0,1.0,1.0\] (white)     | Medium     | Ease in | 1       | 3    | \-                   | \-         | \-        | \-      | \-   |
| GoodBye   | \[1.0,1.0,1.0\] (white)     | Medium     | Ease out | 1       | 3    | \-                   | \-         | \-        | \-      | \-   |
| Puppeteer  | \[1.0,1.0,1.0\] (white)     | Medium     | Instant | 1       | 1 (performed as long as held)   | \-                   | \-         | \-        | \-      | \-   |


## PersonalityProfile Presets

Three presets were developed for the PersonaliyProfile classes: "AFFECTIVE", "PUNK" and "ALOOF".

The "AFFECTIVE" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Affective Idle           | \[1.0,0.55,0.0\] (yellow) | Medium     | Ease in-out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Affective Attention Call | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Circle | 40         | Forward     | 5       | 3    |
| Affective Personality1   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Loops  | 50         | Forward     | 6       | 2    |
| Affective Personality2   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | 1       | 1    | Rect   | 50         | Forward     | 6       | 2    |
| Affective Personality3   | \[1.0,0.25,0.0\] (orange) | Medium     | Ease in     | \-      | \-   | \-     | \-         | \-          | \-      | \-   |


The "PUNK" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Punk Idle                | \[0.5,0.0,0.5\] (purple)  | High       | Ease in out | 2       | 1    | \-     | \-         | \-          | \-      | \-   |
| Punk Attention Call      | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | Spikes | 90         | Alternating | 1.5     | 2    |
| Punk Personality1        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Spikes | 90         | Forward     | 1.5     | 3    |
| Punk Personality2        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 4.5     | 1    | Loops  | 80         | Forward     | 1.5     | 3    |
| Punk Personality3        | \[1.0,0.0,0.0\] (red)     | High       | Ease in-out | 3       | 1    | \-     | \-         | \-          | \-      | \-   |


The "ALOOF" preset includes the following behaviors:

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Aloof Idle           | \[0.0,1.0,0.0\] (green)     | Low        | Ease in-out | 7       | 1    | \-                   | \-         | \-        | \-      | \-   |
| Aloof Attention Call | \-                          | \-         | \-          | \-      | \-   | \-                   | \-         | \-        | \-      | \-   |
| Aloof Personality1   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Forward   | 5       | 1    |
| Aloof Personality2   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 5       | 1    | Straight             | 20         | Reverse   | 5       | 1    |
| Aloof Personality3   | \[0.0,0.0,0.1\] (dark blue) | Low        | Ease in-out | 8       | 1    | \-                   | \-         | \-        | \-      | \-   |


## CreativityProfile Presets

One creativity preset was developed, which includes slow mirror and fast contrast behaviors for all shapes. those behaviors are scheduled differently when the robot enters the different phases of an interaction (as represented in the enumeration [StoryArc](https://github.com/patricialvesoliveira/YOLO-Software/wiki/Mind-Related-Enumerations)). In the rising and falling action, it performs slow mirror movements and in the climax it resorts to fast contrast movements.

| Behavior Name                         | RGB                       | Brightness | Animation   | Dur.(s) | Rep. | Shape  | Speed(m/s) | Direction   | Dur.(s) | Rep. |
| :----------------------- | :------------------------ | :--------- | :---------- | :------ | :--- | :----- | :--------- | :---------- | :------ | :--- |
| Slow Mirror          | \-                          | \-         | \-          | \-      | \-   | Curr. Rec. Shape     | 30         | Forward   | 2       | 3.5  |
| Fast Contrast        | \-                          | \-         | \-          | \-      | \-   | Not Curr. Rec. Shape | 95         | Forward   | 2       | 1.5  |




