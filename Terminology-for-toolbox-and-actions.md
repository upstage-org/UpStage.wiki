# Upstage Spaces
1.	Dashboard: The space where the workshops can be created and managed
2.	Workshop: The backstage of the stage, it can be considered as the offline stage where artists can pre-prepare their scenes and the elements that are needed for their cyberformance
3.	Stage: The space where the live Cyberformance happens 

# Tools
* **Avatar:** An avatar is a graphic object that a player operates to move around the stage and speak, a sort of digital puppet (exists in current UpStage)
* **Avatar Livestream or Webcam:** An avatar livestream is a live broadcast that connects with the performer’s webcam and it serves the same purpose as a regular avatar (exists in current UpStage with plugin) (**hvj** - we usually referred to this as a "stream avatar" or "webcam avatar" - not a big difference, just the other way around; & this could change in the new platform - a stream doesn't need to be an avatar, it was only done that way as it was the best/easiest way to do it at the time.)
* **Backdrop** Backdrops are images or videos that fill the entire background area of the stage (exists in current UpStage) (**hvj** - in existing UpStage it isn't possible to have a video backdrop)
* **Props:** Props are elements that can be used by an avatar or on stage. They can be held by an avatar or be simply put as object in the scene. (exists in current UpStage – only linked to avatars) (**hvj** - we are discussing having props that don't need to be held by an avatar: https://github.com/upstage-org/mobilise/issues/58)
* **Ward:** Props are elements that can be used by an avatar or on stage. They can be held by an avatar or be simply put as object in the scene. (exists in current UpStage – only linked to avatars) (**hvj** - we are discussing having props that don't need to be held by an avatar: https://github.com/upstage-org/mobilise/issues/58)
* **Draw:** Drawing layers allow you to directly draw on stage (exists in current UpStage)
* **Shapes:** Shapes are elements that can be implemented in the stage. Such as circle, square, rectangle and triangle (New) (**hvj** - we discussed this at the last UX team meeting and didn't conclude if this would be useful; perhaps it's a "nice to have" rather than essential?)
* **Audio or Sound:** Prerecorded mp3 files can be uploaded and assigned to the stage (exists in current UpStage)
* **Zoom or camera:** Players can zoom into the stage, it can be used as a camera that moves around the stage (New) (**hvj** - interesting! could this be used for recording the performance? we had quite a bit of discussion about this & decided zoom is one possible feature & camera/recording is another feature https://github.com/upstage-org/mobilise/issues/53 - both need further research)
* **Layers:** Players can move around layers of all the elements in the stage. They will be able to choose which element is on top of another or they can juxtapose elements on top of each other (New) (**hvj** - currently avatars can be moved forward and backward in layers, using the green arrows beside the avatar mirror, but there is no way to know what layer you are on other than seeing your avatar in front of or behind other avatars)// (NOT APPLICABLE ANYMORE) 
* **Scene:** New Scene dialog that organize the media by avatar, props, backdrops, sounds and video. They serve as a folder that includes all elements of a scene. It can be prepared beforehand in the workshop (It will replace the layers option) (New)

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
* **Online Stage:** A container that shows all the actions of the performer to the audience (New)
* **Offline Stage:** A container where artists can prepare their elements before making them visible to the audience (New; discussion - this may also be the "publish/unpublish" state?)
* **Publish:** Making an element in the offline stage visible for the public on the online stage (New - same as online/offline stage?)
* ** Recording:** Artists and the Upstage Team can record the performance so they can keep in their archives. (exists in current UpStage with plugin) (**hvj** - actually not a plugin, you need to do it with other 3rd party software, screen recording; https://github.com/upstage-org/mobilise/issues/53)

# Audience 
* **Audience Chat Window:** Audience members can interact with the performance by typing into the text input field. Audience text is grey, silent and anonymous (exists in current UpStage)
* **Audience Engagement:** Audience members can choose from a set of emojis to express their enthusiasm and reaction while watching the performance. (clapping hands emoji, celebration emoji, hearts emoji, Smile emoji)  This option can be disabled in the workshop by the artists. (New)
https://github.com/upstage-org/mobilise/issues/80

