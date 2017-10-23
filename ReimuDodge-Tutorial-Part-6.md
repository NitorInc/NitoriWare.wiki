# Finishing touches

Nearly done. Now we just need to go over some minor details and get the game fully operational.

## 1. Adding the music

This part's easy! In the project window of the ReimuDodge folder, select _Traits1_ and take a look at the variables that define the stage.

Make one more new folder in ReimuDodge called Music and drag in the music file, _ReimuDodge_Eternal.ogg_, from the assets ZIP folder. Drag this file from the project window into the **Music Clip** setting in the _Traits1_ **inspector**.

Do one more quick check of the settings for _Traits1_. It should now look like this:

![](https://imgur.com/2ieX5sA.png)

Again, make sure you repeat these settings in _Traits2_ and _Traits3_, for the other difficulties.

You'll notice the music doesn't play when you start the game. This is because you have to go to the **Microgame Controller** GameObject in the scene, and under the MicrogameController component's Debug Settings, select "Play Music" (We'll go over these options in the next section). Unfortunately since the Microgame Controller prefab shouldn't be changed, you're going to have to check this box in every difficulty scene to hear it. It's solely for your convenience though, what these debug settings are set to in no way affects how the microgame plays from the base game.

## 2. Final Testing

Still here? Excellent. Now, it's time to test the microgame for real.

### 2a. Shortcuts

Firstly, a big time-saver; play mode shortcuts. You can use the following handy shortcuts while the game is running in the scene editor:

* **R** will reload the game from the beginning.
* **F** will reload the game at a faster speed. Make sure your game isn't impossible once it's sped up!
* **N** will load the next difficulty up. So, if you're testing ReimuDodge1, it will instantly load and play ReimuDodge2. _Note that this will only work after you update the build settings (see step 3)_

### 2b. Debug Settings

In the MicrogameController for each of your scenes is a section called Debug Settings, which contain a number of adjustable functions you can use to test your game:

![](https://imgur.com/jcZBYtp.png)

These settings switch on certain functionality that will normally be enabled in the base game. This lets you easily test aspects of the game you might not have considered, or been able to consider, before. You can change these settings as much as you like since they will only have an effect on the play mode of the scene editor.

Lets explain each one in detail:

* **Play Music**
  * Enables music
  * The music file must be in the **Music Clip** setting of the scene's traits prefab
* **Display Command**
  * Shows the stages command instruction
  * From the **Command** setting of the scene traits
* **Show Timer**
  * Shows the stage countdown timer at the bottom of the screen
* **Timer Tick**
  * Enables the timer ticking noise
* **Simulate Start Delay**
  * Simulate the small in-game delay before the stage "beats" begin
  * This is useful for testing music synchronisation if its relevant to your game
* **Localize Text / Force Localization Language**
  * If the microgame's text has been localized, you can force a specific language with this
* **Voice Set**
  * Change the voiced lines that are spoken (e.g. on win/loss)
* **Speed**
  * Speed up the game to simulate fast modes
  * Alternative to the **F** shortcut

## 3. **Optional:** Edit build settings

This is the one and only time you're going to modify anything outside of the ReimuDodge microgame folder.

In order to test your scenes you have to add them to the Unity build settings.

Go to `File > Build Settings` to open the **build settings window**. With the _ReimuDodge1_ scene open, click _Add Open Scenes_ to add it to the end of the scenes list:

![](https://imgur.com/Ro24qgc.png)

Repeat this for ReimuDodge2 and ReimuDodge3.

### 3a. **Optional:** Microgame practice

And lastly, it's possible to experience the game exactly as it would be played in-game using the _MicrogamePractice_ scene. Although, none of this will be committed to Git so you are welcome to skip this part if you'd like.

Go to `Assets > Resources > Stages > Nitori > Variations` in the **project window** and open the _MicrogamePractice_ scene.

Select the _Microgame Collection_ object under _Game Controller_ and modify _Unfinished Microgames_ in the **inspector** as follows, adding the 3 Traits files from the ReimuDodge folder into their appropriate slots:

![](https://imgur.com/5y8OvqM.png)

Then, select the _Microgame Stage_ object and write "ReimuDodge" in _Force Microgame_:

![](https://imgur.com/muxBRpl.png)

Now, hit play and enjoy your game. With music!

When you're done, exit the scene and remember not to save it.

****

# Commit

Make one last commit adding your trait changes, your music and your changes to EditorBuildSettings.

![](https://imgur.com/OThvAym.png)

****

# Fin

OK, you're done. That's it for the tutorial!

I hope you learned a few useful things along the way.

Now that you've completed our little training course, all that's left is to submit your microgame to the main [[NitorInc repository using a Pull Request|Coder-Intro-Part-3:-Submitting-a-Pull-Request]].