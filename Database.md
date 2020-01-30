# Database

Is sqlite3 available?

Structure:
* A Package contains MP3 files
    * an MP3 file contains phrases
        * a phrase contains 
           * first-language
           * second-language
           * [...further parts]
           * scores... for every learning mode
* Learning modes contain
    * a mode name, like "Pronunciation Training"
    * schedules like e.g. "first:second:record:compare-second" 

A new mode initializes all its scores in all package->files->phrases
A new package->file initializes all its phrases->scores for all modes