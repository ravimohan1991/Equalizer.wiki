Definitions:
- ```Killer```: the player earning a frag
- ```Victim```: the player ```Killer``` kills (belonging to different team)
- ```FC```: the flag carrier (belonging to ```Killer's``` team) running with ```Victim's``` team flag
- uu: unreal units (as of UT99)

The kill is defined a ```Cover``` if either of the following statements is true
- ```Victim``` was within 512 uu of ```FC```
- ```Killer``` was within 512 uu of ```FC```
- ```Victim``` was within 1536 uu of ```FC``` and could see them
- ```Victim``` was within 1024 uu of ```FC``` and ```Killer``` could see ```FC```
- ```Victim``` was within 768 uu of ```FC``` and ```Killer``` could see ```FC``` if they turned (had line-of-sight)

In the code it is implemented [here](https://github.com/ravimohan1991/Equalizer/blob/feb4a965e267a7f0e1b5d356585fbc74ed6dc82b/Classes/Equalizer.uc#L370-L396).

Note that there is different metric system for UT2k4 according to which, I think, 1 uu(UT99) = 1.125 uu(UT2k4).


