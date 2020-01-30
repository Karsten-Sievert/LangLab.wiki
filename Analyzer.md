# Analyzer

This component reads a long MP3 file and separates it into short sections of spoken phrases.

The mean volume envelope is calculated, and a simple volume threshold is used to find the pauses between first and second language phrases.  A certain minimal duration of silence (approx. 1 sec) is assumed.  For spoken phrases, again a minimal duration is assumed.

A certain order of language is assumed, in the simplest case "first language, second language, first...".  Frequently there will be a welcome message that must be ignored.  There may also be a trailer message at the end of the recording.  The order may be more complex, known scenarios include:
* welcome, ||: first, second, :||, trailer
* jingle, welcome, ||: first, second-speaker-M, second-speaker-F, :||, trailer, jingle
* welcome, ||: first, second, second-slow, second-slow, second-normal-variant, :||, trailer...

Due to accidental noise in the recording, errors in sequencing, or flaws in the algorithm, errors in assigning the phrases to languages will occur.  We need a few controls so the user can help us out:

* global (for the package, across multiple files):  
    * Volume threshold, 
    * min duration silence, 
    * min duration speech, 
    * max duration speech
* local in the file:
    * ignore an occurrence of silence and join two sections
    * skip an occurrence of "speech" because it was noise

To get going, implement the global parameters first.