# Architecture of the Application
* A [[Database]] stores information about where to find the individual sound bites, and scores.
* A [[Scheduler]] picks the next sound bite and maintains a short history of previous selections.
* A [[MediaPlayer]] plays the sound bites.
* A [[VoiceRecorder]] records answers. 
* A [[VoiceComparator]] calculates a score from 0..1 for the similarity of recorded and played back voice and reports to the [[Scheduler]].
* Several pages (activities?) allow to skip forward, backward, exit and so on.
* A [[SoundAnalyzer]] cuts the long mp3 into words and phrases and stores pointers to the audio sniplets in the [[Database]].

```
                                  +-------+      +---------------+          /|
                                  |       |      |               |       +-/ |
      +---------------------------+  MP3  +------>  MediaPlayer  +------>+ | |  Speaker
      |                           |       |      |               |       +-\ |
      |                           +-------+      +-------^-------+          \|
      |                              |                   |
      |                              |                   |
+-----v------+     +------------+    |           +-------------+
|            |     |            |    |           |             |
|  Analyzer  +----->  Database  +---------------->  Scheduler  |
|            |     |            |    |           |             |
+------------+     +------^-----+    |           +-------------+
                          |          |                   |
                          |          |                   |
                   +-----------------v-+         +-------v---------+
                   |                   |         |                 |       _ |
                   |  VoiceComparator  <---------+  VoiceRecorder  <-----+(_)|  Mic
                   |                   |         |                 |         |
                   +-------------------+         +-----------------+

```