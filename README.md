# Euromillion-3d-model-sim
lottery draw simulator

Open `Lottery Draw Simulator.html` in a browser. It needs an internet connection the first time, to load the 3D and physics libraries (three.js and cannon-es) from a CDN.

The machines:

The main machine is an upright clear wheel with six thin spokes turning on a front-to-back axle, like the one in the televised draw. Its 50 dark-red balls start lined up in a rack above it, 5 rows of 10.
The stars machine is a glass sphere. Its 12 orange balls start on two clear shelves inside it, 1-6 above 7-12, and a paddle at the bottom mixes them.
Both stand on white pedestals with blue cut-outs.

How it works:

Press Play (or the space bar). The rack's gate slides away and the 50 balls pour through a funnel into the wheel. A lid closes the opening and the spokes start turning.
After 11 seconds the first number is drawn, then one every 3 seconds. Each drawn ball drops out of the bottom of the wheel and rolls onto the rail in front, where the five line up left to right in draw order.
The machines take turns, as in the real draw: once the 5th number has landed, the wheel slows to a stop. Only then do the star shelves tip and drop the 12 stars, the paddle spins up, and after 6 seconds of mixing the 2 stars are drawn.
It stops by itself once all 7 balls have landed. A full draw takes about 40 seconds.
Press it again mid-draw to pause or resume. While paused you can also start a fresh draw.
Old draws are saved in a history list under the machines. Each entry has the numbers, the time and a Replay button that re-runs that exact draw, ball for ball. Copy as CSV puts the whole history on your clipboard so you can paste it into Excel.
You can drag to orbit the camera and scroll to zoom. It also works on a phone.

Fairness:

The winning ball is whichever one is nearest the machine's exit at the moment of each draw. Every draw starts with the balls in the same order, shifted by a few millimetres at random, and the tumbling turns that into a completely different result.
In a test of 40 draws, drawn numbers came evenly from every row and column of the rack and from every column of the star shelves.
The star paddle reverses direction every 1.6 seconds. Without that, the stars rode round in a band and the first star always came from the same side of the shelves.

Limitations:

History is stored only in the browser you use. It won't follow you to another device, and clearing your browser data erases it.
Replay is exact in the same browser. A different browser could, rarely, give slightly different results for the same draw.
Draws made on the earlier version of the machines stay in the history but can't be replayed, because the physics changed.
The machines are modelled from the broadcast; their exact real dimensions, speeds and ball weights are not published.
