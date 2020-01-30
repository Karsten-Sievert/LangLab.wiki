# Media Player

Standard component, 
[see Guidelines](https://developer.android.com/guide/topics/media/), 
called like play(filename, start_time, end_time); which plays the requested audio sniplet.

Later enhancement:  prepare(filename) function to be called early in every phrase op cycle.
This will pre-load the audio file and reduce the start-up time when playing a phrase.

Later enhancement:  Fade-in and fade-out using [VolumeShaper](https://developer.android.com/guide/topics/media/volumeshaper).