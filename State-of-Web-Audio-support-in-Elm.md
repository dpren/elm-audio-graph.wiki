# State of Web Audio support in Elm

Elm takes a "slow and steady wins the race" approach to expanding support for the [web platform](https://platform.html5.org/). Make sure you've read [this section of Elm's Roadmap FAQ](https://github.com/elm-lang/projects/blob/master/roadmap.md#where-is-the-localstorage-package) to understand this. Web Audio standards are still in progress, so it will be a while before we can properly support it.


For this reason, current solutions involve ports - thereby disqualifying them as publishable packages until the time is right for Elm to officially support Web Audio.


## Existing community experiments:


* #### Bespoke DSP via ScriptProcessorNode
    #### [mbylstra/elmu](https://github.com/mbylstra/elmu)
    * low level
    * ideal API
    * requires WebAssembly, JavaScript is too slow

* #### Wrap AudioNode API
    #### [elm-audio-graph](https://github.com/dpren/elm-audio-graph) 
    * high level
    * familiarity



I foresee proper audio support in Elm being more along the lines of [mbylstra/elmu](https://github.com/mbylstra/elmu), more of the “bytecode” approach. With lower level functional DSP supported in Elm, more abstract libraries like web-audio-graph could be written on top of it.



## More context:


#### [W3C Web Audio API Abstract](https://webaudio.github.io/web-audio-api/#abstract)


#### Why support Web Audio?
* Audio apps (DAWs, cloud editing tools)
* Games
* VR
* Science & Education (acoustics, physics, music theory)
* Fun and motivating way to learn programming

