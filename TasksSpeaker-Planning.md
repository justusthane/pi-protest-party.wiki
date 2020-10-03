There are a few different ways to go with the speakers. The easiest would be to have each node *only* have a 3.5mm audio jack, requiring separately powered speakers to be plugged in. This would require only this bonnet: 

[Adafruit I2S Audio Bonnet for Raspberry Pi](https://www.adafruit.com/product/4037)

However, it seems like it would be better if each node included its own internal speakers as well, so that they could be used without additional speakers if needed.

If so, I think it would make sense to use a low-powered speaker like this that could be powered by the same battery powering the Pi:

[Speaker - 3" Diameter - 4 Ohm 3 Watt](https://www.adafruit.com/product/1314)

Can that speaker be soldered onto the L/R out on the above bonnet, or would we need this separate amp?:

[Stereo 3.7W Class D Audio Amplifier - MAX98306](https://www.adafruit.com/product/987)

Another route would be these stereo speakers with included bonnet:

[Stereo Bonnet Pack for Raspberry Pi Zero W - Includes Pi Zero W](https://www.adafruit.com/product/3412)

That's more expensive though, and I don't think we need stereo. Would the stereo speakers be more difficult to integrate into the enclosure? There's also the question of whether we can solder a headphone jack to that bonnet to also provide the necessary line-out for external speakers.

Jake here: I think the 4ohm 3watt speaker would be excellent, and although it could be soldered directly onto the i2s board, it seems like the class D audio amplifier is pretty badass. I assume this would need more battery power, but it adds a gain of up to 18dB which is awesome.

For batteries, I would think a beefy rechargeable fellow would be best. Maybe this is overkill but wifi + loud music is probably a big draw.

[Lithium Ion Battery Pack - 3.7V 4400mAh](https://www.adafruit.com/product/354)

Okay, some amateur circuitry math here: 4400mAh at 3.7V makes about 16.3 watt-hours of battery life, and if the class D amplifier board and 4ohm speaker draw about 3 watts, that means... maybe 5 hours of continuous music, not including the battery-draw of a wifi network.

I can't tell how big the battery is, but it looks like two AA batteries. Nice size for a pocket. Unfortunately, each is $20, which pops the price up by a lot. Instead of rechargeable batteries, we could just use AA batteries, which is wasteful and whatever but would allow potentially unlimited off-grid dance parties.

So, here's what I see for the whole plan. We've got the *mothership node*, which has a big battery, big speaker, a class D amplifier board, and plugs into the audio source. She's loud. We'd only need one mothership, obviously, and I estimate it would be about $50 or so if we use the 4400mAh battery. Then, a *satellite node*, which has a smaller (maybe 1200mAh) battery, speaker, and no external aux cables or connectors. Having a ton of these would be really fun - quantity over volume. I estimate $23 for these. If we replaced a satellite node's speaker with an aux-out board, that could plug into a car stereo, home speaker system, or set of headphones.

[Lithium Ion Polymer Battery - 3.7v 1200mAh](https://www.adafruit.com/product/258)