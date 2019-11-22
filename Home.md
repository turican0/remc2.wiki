# Reverse engineering of game Magic Carpet 2 from assembler to c/c++ language<br />
[Short text about reverse engineering dos code](https://github.com/turican0/remc2/wiki/About-translate-code-from-assembler-to-C-C)<br /><br />
Beta version 0.91 Published!<br />
-added missing DLL<br />
-added setting for game and video speed<br />
-added script for GOG version game data extract<br />
(bug - in first run game crash somebody)<br />
<br />
Beta version 0.9 Published!<br />
-game is full playable without big bugs(maybe :)<br />
-added WIN32 Binary for testing<br />
<br />
Playable beta will be ready soon :)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-11-18%2022_24_13-Remake%20Magic%20Carpet%202.png]]<br />
Table of tests:<br>
<table style="width:100%">
<tr>
    <th>Level Index</th>
    <th>Begin</th>
    <th>In game 1</th>
    <th>In game 2</th>
    <th>In game 3</th>
  </tr>
  <tr>
    <td>Level 1</td>
    <td>OK-190928</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 2</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 3</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 4</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 5</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Secret 1</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Cutscene 1</td>
    <td>?</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Level 6</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 7</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 8</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Secret 2</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 9</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Cutscene 2</td>
    <td>?</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Level 10</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 11</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 12</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Secret 3</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Level 13</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
    <td>?</td>
  </tr>
  <tr>
    <td>Cutscene 3</td>
    <td>?</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Level 14</td>
    <td>OK-191001</td>
    <td>OK-191002</td>
    <td>OK-191002</td>
    <td>OK-191002</td>
  </tr>
  <tr>
    <td>Level 15</td>
    <td>OK-191004</td>
    <td>OK-191004</td>
    <td>OK-191005</td>
    <td>OK-191005</td>
  </tr>
  <tr>
    <td>Level 16</td>
    <td>OK-191005</td>
    <td>OK-191005</td>
    <td>OK-191005</td>
    <td>OK-191005</td>
  </tr>
  <tr>
    <td>Level 17</td>
    <td>OK-191006-with random diffences</td>
    <td>OK-191006</td>
    <td>OK-191006</td>
    <td>OK-191009</td>
  </tr>
  <tr>
    <td>Cutscene 4</td>
    <td>OK-191012</td>
  </tr>
  <tr>
    <td>Level 18</td>
    <td>OK-191012</td>
    <td>OK-191013</td>
    <td>OK-191013</td>
    <td>OK-191013</td>
  </tr>
  <tr>
    <td>Secret 4</td>
    <td>OK-191013</td>
    <td>OK-191013</td>
    <td>OK-191013</td>
    <td>OK-191013</td>
  </tr>
  <tr>
    <td>Level 19</td>
    <td>OK-191018</td>
    <td>OK-191018</td>
    <td>OK-191019</td>
    <td>OK-191020</td>
  </tr>
  <tr>
    <td>Level 20</td>
    <td>OK-191020</td>
    <td>OK-191021</td>
    <td>OK-191021</td>
    <td>OK-191026</td>
  </tr>
  <tr>
    <td>Secret 5</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
  </tr>
  <tr>
    <td>Level 21</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
    <td>OK-191026</td>
  </tr>
  <tr>
    <td>Level 22</td>
    <td>OK-191030-with random diffences</td>
    <td>OK-191103-with random diffences</td>
    <td>OK-191103-with random diffences</td>
    <td>OK-191103-with random diffences</td>
  </tr>
  <tr>
    <td>Level 23</td>
    <td>OK-191104</td>
    <td>OK-191106</td>
    <td>OK-191106</td>
    <td>OK-191106</td>
  </tr>  
  <tr>
    <td>Level 24</td>
    <td>OK-191107</td>
    <td>OK-191115</td>
    <td>OK-191116</td>
    <td>OK-191116</td>
  </tr>
  <tr>
    <td>Cutscene 5</td>
    <td>OK-191116</td>
  </tr>
  <tr>
    <td>Level 25</td>
    <td>OK-191117</td>
    <td>OK-191118</td>
    <td>OK-191118</td>
    <td>OK-191118</td>
  </tr>
</table>
Level 9 and 10 fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level10.png]]<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level9.png]]<br />
Level 8 fixed<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level8.png]]<br />
Upscaling graphics finished, this is comparison of old and enhanced graphics:<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190901-new.png]]<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190901-old.png]]<br />
4 x upscaled sprites fixed. For day levels only now.<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190830.gif]]<br />
Test of 4 x upscaled sprites. Animation and correct alpha channel not works.<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190825-02.gif]]<br />
Fixed lighting feature:(this feature works only in some game versions of original)<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190821-01.gif]]<br />
Editor version 190819<br />
-added better selection of entites<br />
-added checkpoint tables<br />
-added images selection for entites types, any entites subtypes and checkpoints<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190819-01.gif]]<br />
## 0.50(included binary version):<br />
-fixed levels 6 and 7<br />
-fixed select spell type<br />
-fixed any problems with loading level<br />
-many next fixes<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level6-map.png]]<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level7-map.png]]<br />
## 0.49:<br />
-fixed levels 4 and 5<br />
-fixed any problems with castle destroying<br />
-many other fixes<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level4-map.png]]<br />
[[https://github.com/turican0/remc2/blob/wikiimg/level5-map.png]]<br />
Test next editor update...<br />
[[https://github.com/turican0/remc2/blob/wikiimg/190807-01.gif]]<br />
First test of cave level 4 - with interesting diamont roof bug <br />
[[https://github.com/turican0/remc2/blob/wikiimg/190803-01.gif]]<br />
Next update of editor. I rewrite it to kiss_sdl framework, run in separate window now.<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-08-02%2019_29_34-REMC2%20Editor.png]]<br />
I update editor. Now you browse standart levels and change all terrain atributes.<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-07-30%2017_29_35-Remake%20Magic%20Carpet%202.png]]<br />
I started creating a small level editor integrated in REMC2 code. Now only for testing load level procedures. 
In the future it may be used to spread the content of the game.<br />
[[https://github.com/turican0/remc2/blob/wikiimg/2019-07-29%2017_59_42-Remake%20Magic%20Carpet%202.png]]<br />
## 0.48:<br />
-fixed level 3<br />
-fixed any problems with mouse positions(when spell select)<br />
-rewrite any terrain generate functions<br />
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

[Older news - versions 0 - 0.36](https://github.com/turican0/remc2/wiki/index36-0)
