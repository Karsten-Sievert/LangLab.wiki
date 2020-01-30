# Voice Comparator

This is going to be a tricky component.  Main tasks:
* detect when the user has spoken (volume threshold after speech band filtering) and stop recording
* compare recorded and playback waveforms:
    * simplest, compare volume envelope 
    * better, compare sequence of short time (20..50ms) smoothed Mel spectrum frames
    * even better, adjust speech timing by duplicating or skipping frames for best match, adding penalty points for timing differences
    * even better, adjust all spectrum frames for best base frequency match

Implement the simplest solution (volume envelope comparison) first, to get going.  
Possible useful abstraction:  
Simplify the envelope into a series of up/down movements (1 bit per time frame) and compare the resulting bit sequence for best match.
This should get us going and provide a reasonable first estimate of pronunciation similarity.