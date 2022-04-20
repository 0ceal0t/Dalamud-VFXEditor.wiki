Certain animations will have facial expressions (smiling, grimacing, etc.) play during them. The can be specified both in the `.tmb` file and the "Tmb" section of the `.pap` file.

![image](https://user-images.githubusercontent.com/18051158/164334940-98f5e01b-3a51-4ff0-bbe8-b45bc0b63115.png)

The most important thing to remember about modding expressions (and animations in general), is that you need to make sure you have accounted for each race+gender combination, as there are often differences between them. No matter what, animations have access to the poses available in `face.pap`. The paths for all facial animation data is specific for each face. For example, the face 4 female Au'ra smile is `chara/human/c1401/animation/f0004/nonresident/smile.pap`

![image](https://user-images.githubusercontent.com/18051158/164120826-196f6018-4b0f-424c-a7fc-5c5d073e6e47.png)

However, there are many more expressions than just those in `face.pap`. In order to use them, a "face library" needs to be used

![image](https://user-images.githubusercontent.com/18051158/164121105-7503e0e8-9524-4094-84f1-1c17efc1a644.png)

These are similar to `face.pap` in that they are bundled sets of facial animations. In this example, the following file lets the animation use the expressions `cfxf_smile_wk` and `cfxf_wink_l`

![image](https://user-images.githubusercontent.com/18051158/164121215-72ae9f8e-af18-4ee7-a359-b2548f531de6.png)

If you want an animation to be able to use different expressions, you will either need to edit the corresponding face library `.pap`, point to a different face library, or both. Remember that when modifying a face library `.pap`, you will need to do so for all of the relevant races and faces.
