To support custom transition animations, we need to develop animator (animation controller). It is every easy to develop animators.

1. Create an animator class under "IBAnimatable" -> "animator" -> "transition animator"
1. Name it as `***Animator` like `FadeAnimator`
1. Inherit from `NSObject` and confirm to `AnimatedTransitioning` like `public class FadeAnimator: NSObject , AnimatedTransitioning`


TDB