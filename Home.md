The Air Attack game is a port from Scratch [Air Attack](https://scratch.mit.edu/projects/378339018/). The game re-uses a lot of code from [PacMan-ishU](https://github.com/MartinButlerAAA/PacMan-ishU), which has a [Wiki](https://github.com/MartinButlerAAA/PacMan-ishU/Wiki). I did however learn a something while doing this game.

The coreinit/time.h can be used to access the internal time. OSTicksToMicroseconds(OSGetTick()) can be used to get the time in microseconds. Using these APIs I was able to measure the time my processing was taking, to adjust the time delay passed in to OSSleepTicks(OSMillisecondsToTicks(del)).

I set the delay to be 68ms (4 times the period of the 60Hz TV update). I reduced the delay by the screen draw processing time; which gave smooth operation, despite the varying time to process the display. There are likely better ways to schedule the software, but this is simple and works in this case.

The game uses the OSScreen interfaces, which are limited. To do anything more ambitious will need gx2. The approach of adding images as header files is also limited. I had to load the source code to GitHub a few files at a time due to the file size.

I have extended Draw.c and .h to add a scrolling background function:
bool drawBackground(unsigned int xmax, unsigned int ymax, unsigned int ImageP[ymax][xmax], unsigned int xpos, unsigned int ypos);
xmax and ymax are the size of the image. 
xpos and ypos are the position within the image to be displayed.

I have also added scaled image function.
bool scaleImage(unsigned int xmax, unsigned int ymax, unsigned int ImageP[ymax][xmax], unsigned int xpos, unsigned int ypos, float pct);
This can scale the image from 0% to 100%. If a percentage of more than 100% is passed in, the dsiplay is limited to 100%.

The change to pass in the sizes this way allows images of different sizes to be processed. WARNING, however this approach means that code can be written that will go past the end of the data array passed.
