The added complexity from this comes from the fact that _Fire_ is an animation in `action.pap`, while _Fell Cleave_ does not. We cannot simply replace `action.pap`, since it contain almost 100 animations used across all jobs.

First, open the `.pap` of _Fell Cleave_, and click "Havok Export". Also note that the "Havok Index" of _Fell Cleave_ is 0. For this specific example, it is not important, but if this value is anything other than 0, make sure you remember it.

TODO: image

Go to the "Tmb" tab and export the `.tmb` data as well.

TODO: image

Next, open the _File_ `.tmb` file and find the animation Id. In this case, it is `cbbm_mgc_thm_3`

TODO: image

Open the _Fire_ animation (`action.pap`) as both the "Loaded PAP" and "PAP Being Replaced" and navigate to `cbbm_mgc_thm_3`

TODO: image

Click "Import Havok" and select the `.hkx` file you exported earlier. Also note that "Imported Havok Index" field. You can leave it at 0 in this case, but it should always match "Havok Index" from earlier.

TODO: image

Go to the "Tmb" tab, and click "Import Tmb". Select the file which you exported earlier

TODO: image

Also in the "Tmb" tab, find `Animation - PAP Only (C009)` and change it from `cbbm_ws_s13` to `cbbm_mgc_thm_3` so that all of the animation Ids are correct.

TODO: image

Click "UPDATE" and test