This page is intended to keep tracks of the questions and issues raising when porting modules towards 0.6.

# General questions:

- **module or model/view in help patchers** ?
we agreed in Albi that the help patchers should be named after the model (because they can be accessed both by alt-cliking on the model and from the view/module's top left menu) - OK, but should we have a model and a view in this help patcher ? or just a module ? the latter makes it easier to copy/paste, but it might also be confusing ?

- we need an automated script for converting 0.5 preset files to the 0.6 format, see https://github.com/jamoma/JamomaMax/issues/301

- j.model: neither model/documentation/generate nor model:documentation/generate works for generating the documentation

# Module-related notes :
(if possible, also commented in models/views)

- template : 

- 10harmonics~ : why is the factors parameter a list, when the harmonic.*/gain is an array of floats ?

- audiounit~ : do we still need this one at all (now that vst~ handles AU plugins)

- balance~ : should this model have j.in~/out~ ? if not, how do we get the output signal (e.g. for metering…) - maybe just with a j.send~ ? (which BTW doesn't work, Théo)

- input~ : it looks a bit strange that audio/gain is in midi, just to be converted into linear just after - but I guess that it's because you want to handle it in midi in cellists, Trond, right ? - though I guess we should find a better way to do that in the long run… 

- filePlayer~: that was a tough one !!!! I've done my best to understand how this model works, but I guess you'll have to fix a couple things, Trond, to have it working… in particular, I haven't worked on the help patchers

- samplePlayer : that was another tough one. the author of this one should also check. I haven't tried it. I also couldn't figure out where is the UI (maybe there isn't ?) for the loopsync/active and loopsync/mode parameters. 
- samplePlayer2 : I couldn't understand where the module is (was it missing or was it lost with the conversion script ????)


- input% : what is camera/grabber supposed to do ? (more than camera/direct does)
what is camera/updaterate supposed to do ? (couldn't find it in the algorithm)

- gl.videoplane% : unsure about /video/genframe and the way it should be implemented