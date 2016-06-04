# AR-for-sports

## Definition
Augmented Reality (AR) is the concept of superimposing digital content (such as online information and graphics) on top of a view of the real world as seen through the viewfinder of a camera. Our vision-based AR platform uses complex computer vision algorithms, tightly aligns computer graphics, and includes robust tracking and image detection.

## Priorities
* Develop familiarity with Android app development
* Explore Google Cardboard compatibility and development
* (As a starting point) be able to take _single_ image of POV pool game and analyze for optimal shot

## Vision
User will be able to use our app paired with Google Cardboard to aid in pool play. When in view of the cue ball, target ball, and target pocket, the user will use app to get an idea of the optimal shot. Because one's visibility and visual acuity may be slightly decreased with the Cardboard on, the user will not use the Cardboard when taking the shot.

## Android Development Notes and Tips
* All text used in the app should not be hardcoded, rather, they should be made a `resource` and placed in the `strings.xml` file in the `app/res/values` directory. Then text is referenced as `@string/variable_name`. (One reason for this is so that your app can be more easily translated to another language)
* Below is a graph showing the states of an Android app activity. Useful for debugging, i.e.
```
    @Override
    protected void onStart() {
        super.onStart();
        Log.i(TAG, "onStart");
    }
```
![](https://thenewboston.com/images/forum/upload/2014-12-19/5a00eeefae97a8d127f621fdc5ad2ff7.png)

