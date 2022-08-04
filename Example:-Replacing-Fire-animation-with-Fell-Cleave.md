The added complexity from this comes from the fact that _Fire_ is an animation in `action.pap`, while _Fell Cleave_ does not. We cannot simply replace `action.pap`, since it contain almost 100 animations used across all jobs.

First, open the `.pap` of _Fell Cleave_, and click "Havok Export". Also note that the "Havok Index" of _Fell Cleave_ is 0. For this specific example, it is not important, but if this value is anything other than 0, make sure you remember it.

![ex_5_2](https://user-images.githubusercontent.com/18051158/142702445-eaf05999-5766-4a72-aa59-47a14d06a182.PNG)

Next, open the _File_ `.tmb` file and find the animation Id. In this case, it is `cbbm_mgc_thm_3`.

![ex_5_4](https://user-images.githubusercontent.com/18051158/142702474-e5364791-257d-4569-af43-78e9522d3f95.PNG)

Open the _Fire_ animation (`action.pap`) as both the "Loaded PAP" and "PAP Being Replaced" and navigate to `cbbm_mgc_thm_3`.

![ex_5_5](https://user-images.githubusercontent.com/18051158/142702494-c23f7254-ef52-444d-aa42-645378a97355.PNG)

Click "Import Havok" and select the `.hkx` file you exported earlier. Also note that "Imported Havok Index" field. You can leave it at 0 in this case, but it should always match "Havok Index" from earlier.

![ex_5_6](https://user-images.githubusercontent.com/18051158/142702516-dea1a9e7-a136-4225-9bbb-6f1346e93df0.PNG)

Click "UPDATE" and test.