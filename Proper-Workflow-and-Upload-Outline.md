## Art Repo Outline

The Art Repo should be properly named, and ready for importing straight into Unity. You can help me greatly by even making prefabs that are dragged and dropped into the scene ready to go.

`./TransmissionArt` This is the home.  
The code section `./` is signing that it appears on the folder above it in the list (or the highest part of that list). Typically used for Linux it aids us to know that there are folders above it.

**./TransmissionArt**

* Art Concepts 
    - ./Facility [Game World]
       - name.##-##-##.user.jpg
       - name.##-##-##.user.psd
       - logs.txt `for feedback, choosing from multiple iterations, and any fixes. Please update as you go with a changelog.`
    - ./Monster
       - `Please follow the above format.`
    - ./Transmitter BEEPER
       - `Please follow the above format.`

* **Audio Files**
    - ./Ambience
       - ./Area for sound
          - raw.SOUNDFX.wav
          - edit.SOUNDFX.##-##-##.user.wav
          - ./Project Files
             - `Place any project files here please.`
    - ./Monster Sounds
       - `Please follow the above format.`
    - ./Music
       - `Please follow the above format.`
    - ./Player Sounds
    - ./Environmental Sounds (Player interactions)

* **Documentation**
   - ./Minutes from Meetings
      - m_##-##-## `PDF or Word documentation`
   - ./PDF workflows | Art dumps
      - wkf.Subject.##-##-##.user `PDF or Word documentation`
   - ./Story
      - lg.NameofLog.##-##-##.user `PDF or Word documentation`
      - FullStory `PDF or Word documentation`

* **Player Character**

* **Props**
   - ./Propname_user
      - ./00 - Source Files
          - ./Maya
             - propname.user.00##.mb
             - propname.user.00##.mb
          - ./Substance
             - propname.user.texture.00##.spp
          - ./ZBrush
             - propname.user.sculpt.00##.zpr
      - ./01 - Model Exported
          - propname.lo.00##.fbx
          - propname.hi.00##.fbx
      - ./02 - Textures
          - propname.diffuse.tga
          - propname.normal.tga
          - propname.ao.tga
          - propname.metallic.tga (or propname.spec.tga)
          - propname.emmission.tga

***

## Workflow

Start by gathering reference

**Correct Modelling**

Please model using Metres. For scale reference, add a capsule or a box, with a height of 2. This is the height of the character in-game.

Please make sure to have the model at the base of the grid, with the pivot at the middle-bottom of the model. If using multiple models, place them inside a group, and freeze all the transforms separately so no scaling or transforming issues occur when exporting.

**Maya to Unity scaling:**  
Please model using metres inside of Maya. If you don't know how to do this, a video will be added shortly, but here is a general rundown.  

`Windows -> Settings\Preferences -> Preferences`  
`Settings -> Working Units -> Linear -> "meter"`

To export, select your mesh, and go:  
`File -> Export Selection`  
When the file dialog shows up, select the type as a `FBX Export`  

Then in your options on the right side of the dialog, scroll down to 
`File Type Specific Options -> Advanced Options -> Units`
Uncheck `Automatic` and manually set the `File units converted to` to `Centimeters`

Finally, save out using the correct formatting.

To import into Unity for testing, in Unity right click and `Import New Asset` then select your fbx file.  
Place it into the scene (any scene, the sample scene is fine), and make sure that the scale is set to `1x1x1`.  

-TO BE ADDED-  
Add tutorial on making prefabs.

**Working on Unity**

Anyone deciding to work in unity to create scripts or import assets must work on a scene within their own folder as to not modify other peoples work and interrupt workflow.
EG assets/scene/prototypes/B_R_TestingRooms 
This way we will not overlap

Level Builds must be blocked out in Unity with pro-builder and will remain in that form till the level has been confirmed it will not be changing.

***

## Extra Resources

**Nalini Kanta Jena courses:**  
`https://www.udemy.com/weapon-modeling-texturing-for-game-complete-pipeline/`  
`https://www.udemy.com/realistic-character-modeling-for-game-in-maya-and-zbrush/`  
Samples of the above courses on YouTube  
`https://www.udemy.com/realistic-character-modeling-for-game-in-maya-and-zbrush/`