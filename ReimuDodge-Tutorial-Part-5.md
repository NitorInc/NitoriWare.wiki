# Prefabs and Difficulty stages

## 1. Prefabs

A very important aspect of Unity development that we've glossed over until now is Prefabs. Prefabs are, basically, records of scene objects stored as files. We're goint to turn our Player and Bullet objects into prefabs so that we can reuse them anywhere we like.

### 1a. Creating prefabs

First, create a "Prefabs" folder in ReimuDodge. Then, in your scene, drag the Bullet object directly into this prefabs folder in the **project window**. This creates a prefab. Do this for the Player object as well.

![](https://imgur.com/GWf3KKp.png)

### 1b. Editing prefabs

You'll notice that you can click on these prefab files and edit their attributes in the **inspector**. The objects in your scene are **instances** of these prefabs and so any changes to the master prefab will also affect the prefabs in your scene.

Try it out by changing the **Speed** on the bullet prefab.

### 1c. Editing prefab instances

You can also change prefab instances in your scene, just like normal. Doing this will have no effect on other prefab instances until you hit the new **Apply** button in the inspector for that object.

You can utilise this to have different prefabs with different values. For instance some bullets that are faster or have a longer delay.

## 2. Difficulty Levels

Now that we understand how prefabs work, we can use them to quickly recreate our microgame and change the difficulty.

Open the _ReimuDodge2_ scene you created right at the start. If you drag in an instance of the _Player_ prefab and an instance of the _Bullet_ prefab and hit play, the game should still work just like it did before.

But, since this is difficulty level 2, you can add more bullets! Drag more bullet prefabs into the scene and modify each of them to have a slightly different delay, so that they'll fire sequentially.

![](https://imgur.com/jh8qFjA.png)

You can group objects under parent objects like this to stop the scene getting too hectic.

Now, do the same for ReimuDodge3, but this time add even more bullets!

![](https://i.imgur.com/Y7DrAqx.mp4)

And there you have it, we're very nearly done with the tutorial.

# Commit

Commit your prefabs and scene changes; we wont need to change them any more.

![](https://imgur.com/0JUKIld.png)

## [[Part 6 >|ReimuDodge-Tutorial-Part-6]]