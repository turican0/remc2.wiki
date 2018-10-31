I use this method for resampling with sinus amplitude:<br/>
<br/>
Input sound:<br/>
8Bitu: 0 10 30 40 30<br/>
<br/>
Output sound:<br/>
8Bitu low freq: 0 10 30 40 30<br/>
16Bitu low freq: 0 10*256=2560 30*256=7680 40*256=9580 30*256=7680<br/>
First subsample =first_low_sample<br/>
Second subsample=first_low_sample x 0.85 + second_low_sample x 0.15<br/>
Third subsample =first_low_sample x 0.5  + second_low_sample x 0.5<br/>
Four subsample  =first_low_sample x 0.15 + second_low_sample x 0.85<br/>
16Bitu hi freq: 0 326 1280 2176  2560 3328 5220 6912  7680 7965 8630 9295  9580 9295 9630 7965  7680<br/>
And end step(16Bitu to 16Bits) is sub sample - 32768<br/>
[[https://github.com/turican0/remc2/blob/wikiimg/2018-10-31%2014_16_13-Microsoft%20Excel%20-%20Sešit1.png]]






