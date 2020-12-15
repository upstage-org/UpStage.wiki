# Upstage Spaces
1. **Foyer:** this is the public landing page for an UpStage instance (e.g. [upstage.live](https://upstage.live))
* "What's On" - display of current and upcoming public performances: thumbnail image, title, brief description (maybe also participating players?) and live link at show time
* Box Office - how to buy tickets
* Player log-in ("stage door"): enter username and password to access the Dashboard

2.	**Dashboard:** administrative interface:
* create and manage stages (list of stage names; click on name to enter stage; alongside stage names, buttons to edit stage settings, access logs/recordings and clone or delete stage (hvj - need an interface for editing the stage settings; what should be possible here, & why should it be here & not part of the workshop overlay when you are in the stage itself?); display order: first "my stages" then others (alphabetical? chronological? sortable?)
* manage player profile, admins can add and manage players 
* statistics: access statistical reports relating to this UpStage instance
* UpStage admin: customisable settings for this UpStage instance 

3.	**Stage:** The space where the live Cyberformance is created and happens
* Live stage: rehearsals and presentation of cyberformance (Riad: The live stage can be public (Unlocked: Public performance) or private (Locked: Rehearsal) 
* Workshop overlay: where artists can upload media and pre-prepare scenes and the elements that are needed for their cyberformance. It will serve as the media management of a performance. (would this be same as the private/locked stage? hvj: no, because it could be accessed during a public performance) 


### NOTES
***

* _**Online Stage:** A container that shows all the actions of the performer to the audience (New) // (NOT APPLICABLE ANYMORE)_
* _**Offline Stage:** A container where artists can prepare their elements before making them visible to the audience (New; discussion - this may also be the "publish/unpublish" state?) // (NOT APPLICABLE ANYMORE - or it can be called "Workshop" when the overlay is there?)_
* _**Publish:** Making an element in the offline stage visible for the public on the online stage (New - same as online/offline stage?)_

***



# Tools
* **Avatar:** a graphic object that a player operates to move around the stage and speak, a sort of digital puppet; able to speak aloud with text2speech, and text appears in chat and speech bubble.
* **Stream:** an audio-visual feed that can be placed on the stage, moved around, manipulated (made larger / smaller, louder / quieter etc).
* **Backdrop** image or video stream that fills the entire background area of the stage.
* **Props:** Props are graphic elements that can be used by an avatar or on stage. They can be attached to an avatar (becoming a "costume prop") or be placed as object in the scene. (https://github.com/upstage-org/mobilise/issues/58)
* **Wardrobe:** Costumes for avatars that will be linked to them (previously could be inputted in the props) (New) (do we need this term? / Elisa was using this term as costume, when a prop gets attached to an avatar it becomes a costume, maybe we need another word for it)
* **Draw:** tool to directly draw on stage 
* **Audio:** Prerecorded mp3 (or any audio format?) files uploaded and assigned to the stage; tool palette to select, play, stop, mix together, adjust volume etc.
* **Voice:** When you upload a new avatar, you can select a voice for it from the dropdown menu in the upload screen. To change the voice of an avatar that has been previously uploaded, go to edit screen for that avatar and select a new voice from the dropdown menu. In both situations, you can test the voices to decide which one you want. (exists in current UpStage)
* **Scene or set or preset:** ability to save and edit an arrangement of media on the stage and then activate at certain point in a performance. (A scene is more of a vignette and set is more of a scenery, what would be a better term? Maybe we should scratch both and call it presets? I don't know what we concluded from this, should be discussed further)

# Actions
* **Mode:** In the layer tool, artists can choose to overlay, dissolve or screen layers so they can mix together and have different modes and effects in their viewing (New)//(NOT APPLICABLE ANYMORE) 
* **Opacity:** Players can play around with the opacity of the avatar, backdrop, props, drawing or shapes (New)
* **Loop:** Players can repeat and loop a sound, video or image (New) (**hvj** - it is currently possible to loop audio files)
* **Transform:** In the transform setting, players can right click on avatar (or prop?) and are able to move, rotate, scale, flip, mirror and change the z-index and opacity of the avatar, backdrop, props, drawing or shapes (New) (**hvj** - rotating is currently possible, but not easy)
* **Reset:** Players can go back to the way the original element looked like in case they made any changes in the transform setting (New)
* **Clear:** Players can remove all the element on stage (exists in current UpStage) (**hvj** - only removes avatars & props, not backdrops)
* **Delete:** Players can individually delete the elements that they have on stage (exists in current UpStage – Under the name of drop) (**hvj** - "delete" could be confusing, as it implies the item is being completely deleted from the server)
* **Animate:** Players will be able to animate their avatars and choose their movement and actions (exists in current UpStage; discussion about spritesheet animation - how could this work in the new platform?)
* **Fast/Slow:** This button controls the avatar movement – Fast causing the avatar to jump to where you click, and slow causing it to glide there (exists in current UpStage; discussed whether this will be necessary, given the fade in/out and ease in/out options discussed below)
* **Fade in/out:** Players can use a slider to fade an avatar, prop or backdrop in or out; achieveable in CSS
* **Ease in/out:** Players can adjust parameters for avatar movement including speed, bounce, wobble etc; achieveable in CSS
* **Stop:** When the avatar is in animation mode, the stop button stops the animation (exists in current UpStage)
* **Player Chat Window:** Players can use text2speech synthesis, making avatars text into spoken aloud audio.  (exists in current UpStage; players can also type as audience when not holding an avatar)
* **Recording:** Artists and the Upstage Team can record the performance so they can keep in their archives. (exists in current UpStage with 3rd party software, screen recording; https://github.com/upstage-org/mobilise/issues/53)// (Do we want to implement a paid subscription that gives access to a recording option?) 

# Audience 
* **Audience Chat Window:** Audience members can interact with the performance by typing into the text input field. Audience text is grey, silent and anonymous (exists in current UpStage)
* **Audience Engagement:** Audience members can choose from a set of emojis to express their enthusiasm and reaction while watching the performance. (clapping hands emoji, celebration emoji, hearts emoji, Smile emoji)  This option can be disabled in the workshop by the artists. (New) https://github.com/upstage-org/mobilise/issues/80

# Maybe Terms (Can be implemented or removed later on) 
* **Zoom or camera:** Players can zoom into the stage, it can be used as a camera that moves around the stage (New) (**hvj** - interesting! could this be used for recording the performance? we had quite a bit of discussion about this & decided zoom is one possible feature & camera/recording is another feature https://github.com/upstage-org/mobilise/issues/53 - both need further research)
* **Shapes:** Shapes are elements that can be implemented in the stage. Such as circle, square, rectangle and triangle (New) (**hvj** - we discussed this at the last UX team meeting and didn't conclude if this would be useful; perhaps it's a "nice to have" rather than essential?)
