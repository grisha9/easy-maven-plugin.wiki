Profiles has three states:

![image](https://github.com/grisha9/gmaven-plugin/assets/8025831/bbff1bff-e2ff-49f9-af61-c4319aa8213d)

p1 - profile is disable.

p2 - profile is active.

p3 - indeterminate profile.

Is indeterminate state available only for profiles with activation tag. This means that the profile state(disabled/enabled) will be determined by the condition from the activation tag - during maven execution. If the profile does not have an activation tag. then it will have only two UI states - disable/enable.