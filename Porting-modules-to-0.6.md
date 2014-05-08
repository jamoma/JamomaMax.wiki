This page is intended to:
- document the various required steps to port a Jamoma0.5 module to 0.6
- keep tracks of the questions and issues raising when porting modules towards 0.6.

# General questions:

- **module or model/view in help patchers** ?
we agreed in Albi that the help patchers should be named after the model (because they can be accessed both by alt-cliking on the model and from the view/module's top left menu) - OK, but should we have a model and a view in this help patcher ? or just a module ? the latter makes it easier to copy/paste, but it might also be confusing ?

- we need an automated script for converting 0.5 preset files to the 0.6 format, see https://github.com/jamoma/JamomaMax/issues/301

- j.model: neither model/documentation/generate nor model:documentation/generate works for generating the documentation

- in the More subpatcher that is in each audio-module, I guess we should adopt a more 0.6 way of doing things, i.e. either using [j.send /theModule/theParam] or a [j.remote /theModule/theParam] - I (PB) would vote for the latter.
- also I don't find it very handy that the module is not visible when playing with its parameters (in the other tabs) : the best option IMHO would be to have the module subpatcher (the one named Basic) as a separate window. 
- These 2 ideas are implemented in filter~.model.maxhelp

# Module-related notes :
(if possible, also commented in models/views)

- template : 

- 10harmonics~ : why is the factors parameter a list, when the harmonic.*/gain is an array of floats ?

- audiounit~ : do we still need this one at all (now that vst~ handles AU plugins)

- balance~ : should this model have j.in~/out~ ? 

- input~ : there is a comment (in the model) about turning the play button off when loading a new sound. I have managed this with the file name (in the view). Is this OK with yuou, Trond ?

- filePlayer~: that was a tough one !!!! I've done my best to understand how this model works, but I guess you'll have to fix a couple things, Trond, to have it working… in particular, there are some modules missing in the help patchers

- fluidSynth : I don't know fluidSynth so I couldn't try it

- samplePlayer : that was another tough one. the author of this one should also check. I haven't tried it. I also couldn't figure out where is the UI (maybe there isn't ?) for the loopsync/active and loopsync/mode parameters. 
- samplePlayer2 : I couldn't understand where the module is (was it missing or was it lost with the conversion script ????)

- input% : what is camera/grabber supposed to do ? (more than camera/direct does)
what is camera/updaterate supposed to do ? (couldn't find it in the algorithm)

- gl.videoplane% : unsure about /video/genframe and the way it should be implemented