# Intro

**Welcome to the NitorInc microgame coding tutorial!**

In this guide, you'll learn, step by step, how to make a simple microgame code-named: **ReimuDodge**. In the microgame, the player will control Reimu with their mouse and attempt to dodge a series of danmaku bullets.

The tutorial is quite detailed, so if you are not totally new to Unity it's ok to skim through bits of it; the end result is what matters. Just make sure you pay attention to what needs doing at each stage and hopefully you'll learn some useful things along the way.

Don't feel the need to pump this all out in one sitting either. It's a good idea to take small breaks between parts of the tutorial, or to walk away from a problem you're having and come back to it with a fresh mind. Making games is a marathon, not a sprint. Pace yourself well.

If you get stuck at any point or you notice something about the tutorial we could explain better, let us know on the Discord server.

_This tutorial also assumes you've been following the [[Coder Intro|Coder-Intro-Part-1:-Git]] up to [[part 2|Coder-Intro-Part-2:-Unity]] and that you've already got NitorInc (NitoriWare) open in Unity and created a new branch in a local fork of NitorInc called **"Microgame/ReimuDodge/basic-functionality"**._

***But before you start, an important note:*** The *"basic-functionality"* part of the branch name is what defines the scope of your pull request. For this tutorial, we'll be making one pull request from one branch where the game works as a whole. In a real microgame, however, you should be taking smaller steps (i.e. "prototype", "add-difficulties", "add-sound-effects") and submitting a PR for review when that step is met. _This is about more than just making sure your code works. The more the NitorInc. team can look at what you have so far, the more we can advise you on what to change and how to make your game more fun to play! Plus, if something ever comes up and you have to resign from a game, we have a good milestone to pick up from._

All good? OK, lets begin.

****

# Preparation Phase

The helpful folks at NitorInc have kindly provided some art and music to go with this tutorial. Before you start, [download the ReimuDodge assets ZIP file](https://www.mediafire.com/file/l7gwmc7ppc1qay7/reimu_dodge_assets.zip). You'll need it shortly.

## 1. Make the microgame folder

To start off, find the **project window** in Unity (Window > Project if it's not already docked) and navigate to the microgame folder in `Assets > Microgames`

**WARNING:** At the time of writing this tutorial, the microgame folder was located at `Assets > Resources > Microgames`. This still exists in our current repo, but _don't use it_ (unless you started this tutorial when we were still using Unity 5.6, in which case ignore this warning). The images here haven't been adjusted to account for the new folder, but you should be working in `Assets > Microgames` when you create your game's folder and assets.

Now, create a new microgame folder here (`Right click > Create > Folder`), call it "ReimuDodge".

![](https://imgur.com/Yk3BVGE.png)

All of the assets and code for the microgame will be kept inside here.

## 2. Scene template and traits

The first thing to add is the microgame scene file. Create a new folder in _ReimuDodge_ called "Scenes":

![](https://imgur.com/pZFslDw.png)

Unity games are composed of scene files. Each microgame is made via three separate scenes: one for easy, medium, and hard difficulties. NitorInc has a microgame scene template ready to use with a bunch of things already set up, so we'll copy that (as well as use it for every microgame you start).

### 2a. Copy scenes

Navigate to `/Assets/Microgames/_Template/` and right click on the _Template_ file. Select _Show in Explorer_.

![](https://imgur.com/zXgZ2fO.png)

_All files imported by a Unity project automatically generate .meta files which will be visible in your OS's file explorer. They're simple YAML text files that Unity uses to store information about assets. For the most part, they can be ignored. Do commit them however._

Copy Template.unity_ (ignore the .meta file) to your new Scenes folder in _ReimuDodge_. You can do this in your file explorer, or from Unity by selecting the file, pressing the Ctr+D key to duplicate it, and then dragging the file to the folder you want.

Now rename the file to something more appropriate. Microgame scenes files should have the same name as the game itself, with a number on the end to indicate the difficulty level. So, we'll call this file _"ReimuDodge1"_ for difficulty level 1.

_We're also going to need scenes for difficulty levels 2 and 3 but it's simpler to create those later after the first difficulty is complete._

### 2b. Create traits

In the _Templates folder you will have seen another file called Traits. Each microgame has at least one traits file which you can use to customise how the game works. We could copy this one, like we did with the scene template, but this is an opportunity to explain Unity's _scriptable objects_.

Navigate back to the ReimuDodge folder and right click in empty space to get the context window. From here, select **Create > Microgame Traits**:

![](https://imgur.com/W1x4hUx.png)

_These **need** to be in the root "ReimuDodge" folder and not in any subfolders or the game will not work properly!_

Your project should now look something like this:

![](https://imgur.com/pFrD5DT.png)
![](https://imgur.com/U8hxcBV.png)

## 3. Microgame traits

The _Traits_ objects contains meta-info about each stage of your microgame. Select _Traits_ and take a look at the **inspector window** to see all of the customizable settings:

![](https://imgur.com/5NTEhmE.png)

**Breakdown**:

* **Control Scheme** Determines whether the game is controlled by keyboard or mouse.
* **Hide Cursor** Only applicable to mouse-controlled games. Will make the player's mouse cursor invisible.
* **Cursor Lock State** Leave this at None.
* **Duration** Microgames can either be short (8 music beats) or long (16 music beats).
* **Command** The text that will appear at the start of the microgame to inform players of what to do. Since the game will be localized from a text file, this is mostly for debug purposes.
* **Default Victory** If checked, the game will be be won by default. Applicable for games such as this; where the player must avoid a failure.
* **Victory Voice Delay / Failure Voice Delay** Delay (in seconds) before different voice clips are played. Used for sound-design purposes in case the game should wait for a sound effect to finish before a voice clip is played.
* **Music Clip** The music for the microgame stage is placed here. We'll revisit this.
* **Is Stage Ready** Ignore for now, checked when the microgame stage is at a game-ready level.

### 3a. Customize stage settings

For our microgame stage, we will change the following variables:

* Set the **Control Scheme** to _Mouse_.
  * _The player character will be controlled by mouse movement._

* Check the **Hide Cursor** checkbox.
  * _We can hide the cursor since Reimu will be moving with the mouse; effectively replacing the cursor._

* Check the **Default Victory** checkbox to indicate that the game is won as long as Reimu hasn't been hit.
  * _The goal is to dodge bullets so you should only lose if you get hit._

* Add the text _"Dodge!"_ to the **Command** text box.
  * _Usually, you'd discuss what command to put here with your team. This one, however, is fairly obvious._

There are still some things we could tweak, but this should be enough for now.

_Some more complex microgames might have different settings depending on the difficulty level. In these cases, multiple Traits objects are used, one for each scene ("Traits1" "Traits2", etc). We don't need to worry about that for this game._

## 4. Open the ReimuDodge1 scene

Open up the _ReimuDodge1_ scene in Unity. This will bring up the scene view for the scene along with a view of the object hierarchy. You'll notice in the **hierarchy window** there are two objects already in the scene (from the template we're using): _Microgame Controller_ and _Main Camera_. In Unity speak, these are **GameObjects**.

![](https://imgur.com/eNhTbWb.png)

We don't need to mess with those just yet. For now it's enough to know that they need to be in the scene in order for the scene to function as a microgame.

## 5. Set the game aspect ratio to 4:3

Hit the play button at the top of the scene view or switch to the _Game_ tab. This is where you'll be able to test the game while developing it. However, the default aspect ratio, **Free Aspect**, is not correct. Make sure this is set to **4:3**, since this is what NitorInc is fixed at.

![](https://imgur.com/MQeZq69.png)

****

# Commit to Git

It's good programming practice to do regular, small commits every time you add something new.

Open up to your Git program of choice (I prefer Github desktop) and, making sure you're on your newly created **Microgame/ReimuDodge/basic-functionality** branch, add the contents of your ReimuDodge folder and commit the new files with a short message.

Refer to [[part 1 of the coding intro|Coder-Intro-Part-1:-Git]] for a git refresher if you're having any trouble.

_Warning: Because Unity automatically creates .meta files for anything in a resource folder, having an empty folder in your project will cause problems with the repository when switching branches (git wont commit a folder but will commit its .meta file). Make sure you only commit new folders if they have files in them._

_Double warning: Remember not to commit any files that are outside the ReimuDodge folder. For instance, don't commit changes to ProjectVersion.txt if you've loaded the project a different version of Unity. Modifying folder settings in windows can also create random Thumbs.db files, so watch out._

_Tripe warning (with cheese): This might seem obvious, but you should save your changes with Ctrl+S before you make any commits. What might be less obvious is that saving your scene also updates other non-scene files you've edited, such as prefabs, animations, etc. So even if your scene was saved after you last edited it, make sure to give it another Ctrl+S before committing to to make sure everything all your files are shiny and up-to-date._

The warnings there are super important to keep our game's Github fresh and clean, so if anything doesn't click with you don't be afraid to ping us about it.

Assuming you're all good, your commit should look something like this:

![](https://imgur.com/35yOAjn.png)

_Make your commit messages clear and concise. This one is just an example (you do not need to add "Part 1")._

Take note of how Github is tracking every file in the project you change, add, or remove. Take advantage of this extremely useful feature by making sure that everything edited is within your microgame's folder (excluding the auto-generated .meta for said folder). If you find a changed file out of place, either revert its changes by right clicking it and selecting "Discard Changes" (WARNING: this will revert the file's contents to before you changed it, so think before you act) or simply uncheck the checkbox on the left to tell Github not to include this file in your commit. If you must change something outside of your microgame's folder for any reason, notify us beforehand so we can work out any potential issues.

## [[Part 2 >|ReimuDodge-Tutorial-Part-2]]