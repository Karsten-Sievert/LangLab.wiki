# Activity Fragments
The app only has one Activity, but many Fragments.

Fragment content:
- Title fragment:
   - Continue button, click to continue the last rehearsal session
   - list of packages (each consisting of a set of audio files), click to open package fragment
   - Plus button to add a new package
- Package fragment:
   - Package name (Company and Product name)
   - Edit button, click to change Package settings (name, ...)
   - available rehearsal modes, click to start
   - Plus button to add a rehearsal mode
   - list of audio files, click to configure and check the extraction of sound bites
   - Plus button to add another audio file
- Rehearsal fragment:
   - little blobs representing the sound bites (cheap replacement:  Slider with index to sound bites)
   - Back button to repeat the last sound bite
   - indicator area for similarity estimator, click to manually signal Know/Don't-Know
   - Stop with back button
- Add Audio fragment
   - ...

