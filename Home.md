# Reverse engineering of game Magic Carpet 2 from assembler to c/c++ language<br />
[Short text about reverse engineering dos code](https://github.com/turican0/remc2/wiki/About-translate-code-from-assembler-to-C-C)
<br /><br />
regression fixed - this bug is in original game, too<br />
when run game with "skipscreens" comand line variable, in first run, game menu is black<br />
## 0.47(included binary version):<br />
-first two levels fixed, and playable as in original game<br />
-128x128 textures, 640x480 and best graphics in default<br />
-fixed many errors<br />
-many fix of 64bit version - now can run game, game menu work, level select map work, but game not playable<br />
regression: you must restart game after set language<br />
## 0.46:<br />
-second level mosty playable(can not finish, and next minor bugs)<br />
-added 128x128 textures(any water tiles not cleaned now)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-07-15%2020_22_04-Remake%20Magic%20Carpet%202.png]]<br />
<br />
Experimental 128x128px textures works!! :) <br />
[[https://github.com/turican0/remc2/blob/wikiimg/190710-03.png]]<br />
<br />
Next test...<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190710-2.gif]]<br />
<br />
I test texture engine for use bigger textures(game have cyberpunk look :)...<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-07-10 19_18_24-Remake Magic Carpet 2.png]]<br />
<br />
Black name of enemy wizard fixed...<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190709-01.png]]<br />
<br />
I test ESRGAN neural network for upscale texture from 32x32 to 128x128 pixels in future(original textures on bottom and resized on top - used manga109 model)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/test_texture_enlarge.png]]<br />
<br />
## 0.45:<br />
-fix many differents in dword_0xA4_164 structure<br />
-fix many loading problem<br />
-level two particly playable(with black enemy sorceler name and drop game after meet with him)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190702-01.gif]]<br />
<br />
## BUG - autocomplete game after load :) <br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-06-26%2019_53_10-Remake%20Magic%20Carpet%202.png]]<br />
<br />
## 0.44:<br />
-first level can play same as original(again)<br />
-now find how fix of this bug:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190618-01.png]]<br />
<br />
## 0.43:<br />
-again can play level 1 now(without ending)<br />
<br />
## Fan video of BUG - mana on run :) ---<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190612-01.gif]]<br />
<br />
## 0.42:<br />
-state similar as revision 0.30<br />
<br />
## 0.41:<br />
-again fixed first 7 frames<br />
-similar bugs to revision 0.27<br />
<br />
## 0.40:<br />
-tons code after arrays to structs rewriting fixed<br />
-count bugs is similar as Release 0.25<br />
<br />
regressions - game can not run at now - I must analyse whole start game and rewrite next structures<br />
<br />
-tons code after arrays to structs rewriting fixed<br />
-count bugs is similar as Release 0.25<br />
## --- rewriting dword_0xA0_160 structure complete---<br />
Rewriting dword_0xA0_160 structure:<br />
At now(15.05.2019) <br />
150000 of 150000 lines<br />
## --- rewriting dword_0xA4_164 structure complete---<br />
Rewriting dword_0xA4_164 structure:<br />
At now(13.05.2019) <br />
150000 of 150000 lines<br />
## --- rewriting second structure complete---<br />
Rewriting second structures:<br />
At now(09.05.2019) <br />
150000 of 150000 lines<br />
## --- rewriting main structure complete---<br />
I rewriting bytearray to struct entity type_str_0x6E8E.<br />
This step is very important for better code readability and 64x build version.<br />
The transcript will last 1 weeks, and then I expect many regressions.<br />
At now(21.4.2019) <br />
114000 of 114000 lines substructs with 3d axis<br />
and 114000 of 114000 lines of main structure rewriten.<br />
## 0.39:<br />
-HI-res fixed<br />
-fixed carpet position in level menu<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-03-24 16_24_21-Remake Magic Carpet 2.png]]<br />
## 0.38:<br />
-First test HI-res<br />
-finded problems with texts, menus and terrain<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-03-21 20_46_03-Window.png]]<br />
## 0.37:<br />
-Can play level 1 as original<br />
-in game music<br />
-can load and save game<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-03-20 19_20_08-Remake Magic Carpet 2.png]]<br />
## 0.36:<br />
-fixed second level of castle<br />
-!!!can finalize level I!!!(without fireflys now)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190311-01.gif]]<br />
## 0.35:<br />
-fixed bad rendering(blurr effect)<br />
-fix many errors<br />
-fix spell menu<br />
-add fullscreen switch by ALT+ENTER<br />
-fix some crashs<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190308-01.gif]]<br />
## 0.34:<br />
-fix billboard draw bug<br />
## 0.33:<br />
-fixed many problems with castle creating<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190224-06.gif]]<br />
## 0.32:<br />
-fixed and rewriting many some structures<br />
-begin of fixing castle creating<br />
Funny clip with incorrectly castle creating:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190219-01.gif]]<br />
## 0.31:<br />
-fixed all key(maybe :)<br />
-fixed spells fire and posses<br />
[[https://youtu.be/2g4Ro1ulMvg]]<br />
## 0.30:<br />
-fix in game menu(mostly)<br />
-can fly over one level<br />
(can not use spells, change reflections, resolutions, brigtness and etc. not work)
[[https://github.com/turican0/remc2/blob/wikiimg/190210-02.gif]]<br />
## 0.29:<br />
-fixed begin of game<br />
-fixed help system<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190205-01.gif]]<br />
## 0.28:<br />
-fixed first 110 frames!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/181202-02b.gif]]<br />
## 0.27:<br />
-many fixes hidden in code<br />
-fixed first 7 frames!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-01-29-19-55-46.gif]]<br />
## 0.26:<br />
-many fixes hidden in code<br />
-fixed first 3 frames!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190122-01.png]]<br />
## 0.25:<br />
-many fixes hidden in code<br />
-first frame is same as original!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190115-01.png]]<br />
## 0.24:<br />
-fixed menu texture<br />
-fixed minimap<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190101-02.png]]<br />
## 0.23:<br />
-fixed textures<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190101-01.png]]<br />
## 0.22:<br />
-fixed some rendering errors<br />
[[https://github.com/turican0/remc2/blob/wikiimg/181230-01.png]]<br />
## 0.21:<br />
-fixed cleaning game screen<br />
-first successfull texture drawing<br />
[[https://github.com/turican0/remc2/blob/wikiimg/181228-01.png]]<br />
## 0.20:<br />
-fixed pallette<br />
-fixed spell<br />
-some minimap problems fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/remc2-20.png]]<br />
## 0.19:<br />
-fixing many structures<br />
-first in game graphics<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-12-16 11_58_32-Kalkulačka.png]]<br />
## 0.18:<br />
-loading level product same data as original<br />
-retyping and fixing hundreds functions<br />
-fixed first bug from original<br />
original in dosbox:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/181202-01.gif]]<br />
remake:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/181202-02.gif]]<br />
## 0.17:<br />
-fixed Load, Save, Restart and Exit button in Map Menu<br />
-add czech translation<br />
-fix load level initialize<br />
-begin of fixing game draw pipeline<br />
[[https://github.com/turican0/remc2/blob/wikiimg/Q80aCh4dJE.gif]]
## 0.16:<br />
-map menu graphics full fixed!<br />
-added config<br />
-added alternative music<br />
[[https://github.com/turican0/remc2/blob/wikiimg/PQUSs1Fmei.gif]]
## 0.15:<br />
-add sound and music(many and many work with rewrite MSS 3.02)<br />
-added SDL2 support<br />
-fix any errors, can go to game map<br />
[devevelopment video 2](https://www.youtube.com/watch?v=5w8r0nF2cng)<br />
[Text about wave resample from 11025 8bit to 16bit 44100](https://github.com/turican0/remc2/wiki/Resampling-sounds-from-8bit-unsigned-11025-to-16bit-signed-44100)
## 0.14:<br />
-can open load menu<br />
-can open save menu<br />
-fixed setting keys<br />
-fixed setting keys menu<br />
-can open game progress menu<br />
[[https://github.com/turican0/remc2/blob/wikiimg/NXkF6pnWTp.gif]]
## 0.13:<br />
-fixed language menu<br />
-fixed change name menu<br />
-added basic get key routine<br />
-can exit from game!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/PDhco6zD3l.gif]]
## 0.12:<br />
-main menu is fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/CFOLju9Ko7.gif]]
[devevelopment video 1](https://www.youtube.com/watch?v=xeXa59MV7M4)
## 0.11x:<br />
-main menu with bad pallete and other problems is running<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-09-22%2015_26_31-NotificationsForm.png]]
## 0.11:<br />
-fixed text rendering<br />
-can play all intro<br />
[[https://github.com/turican0/remc2/blob/wikiimg/kOx5dXyD7P.gif]]
## 0.10:<br />
-fixed load and save language config<br />
-can play part of intro<br />
[[https://github.com/turican0/remc2/blob/wikiimg/wYSraoOUQv.gif]]
## 0.09:<br />
-fix cursor draw subroutine<br />
-can select language<br />
[[https://github.com/turican0/remc2/blob/wikiimg/B2cUKMCJqa.gif]]
## 0.08:<br />
-added mouse cursor!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/aiOmurBhwq.gif]]
## 0.07:<br />
-rendering fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/j3hitabfiC.gif]]
## 0.06b:<br />
-something fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/XJpfcu3JLa.gif]]
## 0.06a:<br />
-repair showing texts and some multisprites<br />
remake in left, original in right<br />
[[https://github.com/turican0/remc2/blob/wikiimg/lzBCNr2r0c.gif]]
## 0.06:<br />
Text frames is works!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/hMQ8xp82Je.gif]]
## 0.05c:<br />
Fixed!<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-09-06%2019_44_04-NotificationsForm.png]]
## 0.05b:<br />
Sprite readed now I must fix position on the Screen:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-09-06%2011_00_47-.png]]
## 0.05a:<br />
I find best method for read dat/tab sprites:<br />
-i test original code and read code of freesynd project<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-28 18_12_02-NotificationsForm.png]]
[[https://github.com/turican0/remc2/blob/wikiimg/PXFASXhazW.gif]]
## 0.05:<br />
-add primitive console mode<br />
-repairing fade pallete<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-26%2014_33_40-Remake%20Magic%20Carpet%202.png|alt=ver0.05]]
<br />
## 0.04:<br />
-fixed pallette<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-25%2016_22_16.png|alt=ver0.04]]
<br />
## 0.03:<br />
-fixed resolution<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-25%2013_33_04-Window.png|alt=ver0.03]]
<br />
## 0.02 - first graphics:<br />
-show first graphics<br />
this is distorted version:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-24%2020_50_47-Window-remc2.png|alt=ver0.02]]
of this original screen:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-24%2020_51_53-Window-orig%20mc2.png|alt=ver0.02]]
<br />
## 0.01 - first release:<br />
-can compile under Windows/Visual Studio<br />
-repair some structures<br />
-replace rnc utilites<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2018-08-11%2016_51_18-C__prenos_remc2_Debug_remc2.exe.png|alt=ver0.01]]
[Older news - versions 0 - 0.36](https://github.com/turican0/remc2/wiki/index36-0)
