# Nature doesn't solve equations (and why would it??)

So, have you ever thought about mother nature? If yes, then you'd know it is a beautiful masterpiece! Yes right, but nature's masterpieces are not just visuals, the other masterpiece I'm talking about is that nature doesn't solve equations, it just obeys physical laws and constraints. Look and/or zoom at water flowing downhill or just flowing, do you see the water molecules counting or calculating something? Obviously no! And of course, we almost always confuse the description (math equations) with the actual mechanism.

---

And recently, PewDiePie uploaded a video where he got access to a biocomputer (computer using real brain cells) from Cortical Labs, and if you remember it, it's the one that taught brain cells to play pong and Doom. So basically he used that access to make those brain cells learn to play trombone champ... and yeah it learned but they didn't master it (mostly OK/NICE/MEH which is about 70% accuracy)... (though he ran it on Hostinger which is a cloud VPS + the Cortical Labs' API, so it's not even fully local)

---

And most people think that the neurons do some internal calculations and math and make some kind of world model of trombone champ because they hate unpredictability (free energy principle)..

---

But there's a framework called Energy Homeostasis Principle (EHP for short) which argues that neurons don't do that because they hate unpredictability or stuff and they definitely don't do error minimization math or something. The EHP researchers think that they do stuff because they need it to survive, by balancing energy consumption and energy production. 

---

"So wait, how does balancing energy make neurons play games???" Well, they don't actually want to play any sort of game... they don't have eyes or ears and definitely don't know what a trombone is (all they experience is electricity and chemistry stuff). 

---

So when the neurons miss a note (or do bad things you don't want), the environment (or the system whatever) sends stressful/chaotic electrical bursts back into the neurons (like the 20 Hz for 2 seconds pulse in Vergara et al., 2019). And the burst drains their energy (ATP) like hell faster than they can recharge/produce, then the low energy forces synapses to mutate/weaken/shift randomly (plasticity) until the burst calms down, and oh well good luck for them since that only happens when their outputs accidentally hit the correct notes, and once the burst finally calms they just stop at OK/NICE/MEH instead of optimizing for 100% accuracy the way you do with NNs. 

---

Jaras et al. (2025) proved with simulation that without energy constraints, the neurons will fire whatever they want all the time (max firing), and energy constraints by themselves force the neurons to be stable, sparse, and silence extra neurons (dark neurons).

---

"And why should I care about this??" Because data centers are literally draining public electricity, and do they ever care about privacy?? And even Felix's Odysseus (his war on cloud AI) is still like trapped in matmul math.. and why are analog engineers spending power just to suppress noise and drift??? Like why are we trying to mimic digital and make everything super duper perfect clean math... oh man.

---

And also, if the adaptation is in the physical hardware itself (mortal computation) instead of numbers in RAM, the big tech literally can't do anything about it (unless Sam Altman comes to your house, and I'm concerned he would do that). Privacy actually becomes the physics itself!! Not some software stuff!

---

"Now, what the hell do you want us to do about that??" Okay so... if the trick isn't some magical consciousness shit (just cells starving), then we don't need to pay $35k for a thing that needs to be replaced within 6 months or pay a really miserable amount of money for an 800W GPU just to test and experiment with it. And now I dare y'all to build a zero-math analog  circuit with these rules:
1. Track 1D stuff (like the trombone champ or pong)
2. No microcontroller/python math stuff for the learning loop 
3. Local capacitors/power rails starve on misses, and that starvation is what physically changes the resistance/gains between parts (using parts like vactrols/LDRs, analog charge integrators, JFETs, or memristors) so it can rewire until the slavery ends (but don't worry they won't fight back trust me).
4. Keep the noise and stuff, and you can disturb it anytime while learning to see if it adapts.

---

And I know I know this def won't make Sam Altman change his mind and won't make the breadboard become conscious or something, and I'm not even an engineer or neuroscientist myself, I'm just issuing the concern and dare. But all it takes is one person filming analog circuits doing adaptation to break the chains of "YoU nEeD cLoUd CoMpUtInG fOr CoMpLeX bEhAvIoRs" and other chains will potentially break too, but we'll see.

---

Links/sources:
- The video so you can correct me and stuff: https://youtube.com/watch?v=1BWgpPdk75I
- Vergara et al. (2019): https://doi.org/10.3389/fncom.2020.599670 
- Vicencio-Jimenez et al. (2022): https://doi.org/10.3389/fnsys.2021.782781
- Jaras et al. (2025): https://doi.org/10.1371/journal.pcbi.1013148
- Jaras simulation code: https://github.com/Wiss/edsnn

(and sorry for the bad markdown lol)
