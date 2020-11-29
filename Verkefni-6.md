## Lýsing á verkefni þar sem þið lýsið því sem þið gerðuð
> #### Sýnið útreikninga á gírhlutföllum
> #### Þarf að lyfta 1kg með mótor, hæð skiptir ekki máli. Þyngdarhröðun jarðar er (9.8m/sek^2 ) 
[Arduino mótor](https://components101.com/servo-motor-basics-pinout-datasheet)
##### Torq: 2.5kg-m

við getum notað f (N) = m (kg) x a (m/second^2) til að finna út hversu mikil kraft þarf til að lyfta 1kg.
f(N) = 1kg x (9.8m/second^2) = 9.8N-m núna vitum við að það þarf 9.8N-m til að geta byrjað lyfta 1kg.
mótorinn á fullum hraða getur gefið út 2.5kg-m eða (2.5kg-m * 9.80665 N) = 24.5N-m
þannig það er með (24.5/9.8) = 2.5 sinum meiri kraft en þarfnast til að lyfta 1kg.


torq mótors er 2.5kg-cm breytti því yfir í g-cm Þá breytist það í 2500g-cm og svo yfir í 24.5N-cm
m= F/g eða 24.5N/9.8m/sek^2  = 2.5kg-m breytt í 2500g-m = 250000g-cm.

Til að lyfta 250g finnum við gear ratio, 250g/250000g = 1000 
Gírahlutfall: 1/2 * 1/2 * 1/2 * 1/5 * 1/5 * 1/5 = 1000 eða 1:1000

Það er líklega villa hérna víst að vitið mitt um eðlisfræði er ekki það góð. ég vill reyna að læra meira um þétta þannig ef þú gætir leiðrétt allir villur hjá mer væri ég mjög þákklátur.


## Mynd af tannhjólum sem þið gerið Inkscape
> #### Hannið tannhjól og gíra í Inkscape.
Mynd af tanhjóli og gírum sem eru 1/2 * 1/2 * 1/2 * 1/5 * 1/5 * 1/5 = 1:1000
![Mynd](https://github.com/sveinnoli/vesm1_h20/blob/master/Verkefni6/gears.png)
[Svg skrá af tanhjólum](https://github.com/sveinnoli/vesm1_h20/blob/master/Verkefni6/gears.svg)
## Mynd af talíu sem þið hannið
> #### Hannið talíu sem nægir sem viðbót við gírana að lyfta 1 kg.
![Snatch blocks](https://github.com/sveinnoli/vesm1_h20/blob/master/Verkefni6/snatchblocks.PNG)