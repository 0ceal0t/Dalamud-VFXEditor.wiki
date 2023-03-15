If you are on this page, you probably got a warning after opening a movement-related `.tmb` file

> **IF YOUR AREN'T FAMILIAR WITH ANIMATION MODDING STOP AND ASK FOR [HELP](https://github.com/0ceal0t/Dalamud-VFXEditor/issues)**

Improperly modifying this file is potentially detectable, so proceed with caution and **make sure to read this whole document**


***

The two important sections to note are in the "TMFC" tab, and the `C117` entries located in "Actors"

![image](https://user-images.githubusercontent.com/18051158/225410600-26af3d84-3f90-4746-9016-b504a5656faf.png)

![image](https://user-images.githubusercontent.com/18051158/225410763-e04650a0-767b-4522-8f1d-0bc7ce725ff6.png)

These should not be modified or remove **EXCEPT** in the following case:

The value of `TMFC ID` in `C117` **MUST** match the Id of the TMFC item. In the pictures above, notice that they are both `25`. The Id of either of them can potentially change if you add or delete elements, so double-check it before updating the file.
