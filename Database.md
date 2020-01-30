# Database

use  android.database.sqlite, encapsulated in [Room](https://developer.android.com/training/data-storage/room)

Structure:
* A Package contains MP3 files
    * packageID
    * description
    * an MP3 file contains phrases
        * fileID
        * (parent) packageID
        * file_name
        * description
        * a phrase contains 
           * phraseID
           * (parent) fileID
           * audio sniplets:  first-language, second-language, [...further parts]
               * snipletID,
               * (parent) phraseID
               * start_time, 
               * end_time
               * type (0: ignore/intro/...;  1:  first language;  2,3,...: second/... language/variant)
               * text (unused, for later forward compatibility)
           * scores... for every learning mode
               * scoreID
               * (parent) phraseID
               * score (0.0 ... 1.0)
* Learning modes contain
    * modeID
    * name, like "Pronunciation Training"
    * (applicable) packageID
    * mean quality (self learning expectation coefficient, 0.0 .. 1.0, init: 0.5)
    * schedules like e.g. "first:second:record:compare-second":
        * scheduleID
        * (parent) modeID
        * scheduled operations:
            * opID
            * (parent) scheduleID
            * sniplet->type
            * (float) vararg (e.g. threshold for repeat)
            * op_type (play/record/compare-first/compare-second/pause/repeat/...)

A new mode initializes all its scores in all package->files->phrases

A new package->file initializes all its phrases->scores for all modes

Schedule templates are provided (in DB or in code) and serve as starting points for learning mode schedules.