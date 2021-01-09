Anim Tools
==========

* * * * *

Locinator
---------

Last Updated: August 2017

### Overview

![image](https://camo.githubusercontent.com/bc29072ee74d786363d5a3bc24b89422169f4f41f2d03faa32212a0e72e024d9/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f7669645f312e706e67)

Until we get embeded video sorted. Please use this link: <https://player.vimeo.com/video/205330429>

cgmLocinator is a tool for matching objects to locators or other objects as well as creating update-able locators in a myriad of ways.

In early 2017, we undertook a rewrite of cgmLocinator as a part of our new marking menu push and core rewrite. New locator types and a conversion from a traditional ui to a marking menu are a part of this push.

![image](https://camo.githubusercontent.com/bb3cbf015c9cbcb5ebc11939b88f9993532fc1fa1f3a33efb04ff22607037a0d/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d61696e2e706e67)

**What can I do with it?**

-   Track a ball in a characters hand for a short while
-   Snap a foot or hand in world space over time if the rig you are using does not support space switching
-   Track a mid point
-   Give a character multiple hand hold positions on a staff or other prop to snap to.

* * * * *

### Accessing

1.  UI  
    -   Top cgm menu - `CGM> animation> cgm.locinator`
    -   1.0(legacy) is in the `CGM> Open Tool Window`
    -   Marking menu (several of them) - `Locinator`

2.  Python

``` {.sourceCode .guess}
import cgm
cgm.core.tools.locinator.ui()
```

* * * * *

### UI

If you open the ui, you should see something like this:

![image](https://camo.githubusercontent.com/bb3cbf015c9cbcb5ebc11939b88f9993532fc1fa1f3a33efb04ff22607037a0d/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d61696e2e706e67)

The UI has two main parts. The top menu and the tab section.

> **tip**
>
> Most things that are in the UI may be accessed in the Marking Menu\_ and vice versa.

* * * * *

#### Menu

The top menu is where we can set options and mess with the buffer.

* * * * *

**Options**

![image](https://camo.githubusercontent.com/dcf27e89efb1b926105d671583c70f53a498ebb64a5284ba05b10bf27e58ac52/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d656e754f7074696f6e732e706e67)

**Match Mode**

![image](https://camo.githubusercontent.com/272b8751e3f5c62f1850fab503a690fc292ae18c52e1afbe210608ee3ec192a5/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d656e754d617463682e706e67)

Change between the match mode options.

-   **Match Mode Options**  
    -   `point` - Only snap position
    -   `orient` - Only rotation
    -   `point/orient` - both

**Bake Keys**

![image](https://camo.githubusercontent.com/d2c8ae66f05d955d6814472c639bee67368f670fab2ce6d9505cfa1ba2edb62f/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d656e7542616b652e706e67)

-   `loc` - use keys of the loc
-   `source` - use keys of the source
-   `combine` - combine keys of both
-   `frames` - every frame in range
-   `twos` - in range, on twos
-   `threes` - in range, on threes

**----------------**

-   `Tag selected` - Tag any objects to a locator or another objects as their match targets
-   `Clear selected` - removes the attributes used for our purposes

* * * * *

**Buffer**

See the Match Buffer\_ tutorial for more details.

![image](https://camo.githubusercontent.com/6e9c31a0cfe3c142f5a0f0c1968cf314a2e959b0c6b2857e1203f0155c6a9500/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d656e754275666665722e706e67)

-   `Define` - Whatever is selected will now be the buffer
-   `Add Selected` - Append to the buffer
-   `Remove Selected` - ...
-   `Report` - Report the buffer to the script editor
-   `Select Members` - Select the buffer
-   `Clear` - Empty the buffer

* * * * *

**Help**

![image](https://camo.githubusercontent.com/a726067d31a5f7c682f7a924adac6ce98ce700128538100bec15129c3be8245a/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d656e7548656c702e706e67)

-   `Report Loc Data` - gives a rundown on out your selected is seen by the locinator system
-   `Get Help` - WIP
-   `Log Self` - Dev tool. Reports what is locally stored to our ui.

### Tabs

**Update**

**Bake**

As a refresher, it should look like this:

![image](https://camo.githubusercontent.com/bb3cbf015c9cbcb5ebc11939b88f9993532fc1fa1f3a33efb04ff22607037a0d/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694d61696e2e706e67)

**Update**

-   `Self` - For each item you have selected, will update it if a loc, will match it if it has a cgmMatchTarget
-   `Target` - For each item you have selected will update their cgmMatchTarget. If that target is a loc, will upate it as such.
-   `Buffer` - Updates any objects in your buffer. If your buffer is empty, it gave your index finger a bit of exercise.

**Bake**

-   `Slider` - Bake the time slider
-   `Selected` - Bakes selected time range
-   `Scene` - Bakes the scene
-   **Targets**

    > -   `sel` - Working with selected objects
    > -   `buffer` - Working with buffer objects

-   `<<<` - Back in timeline
-   `All` - All frames following the other settings
-   `>>>` - Forward in timeline

**Create**

The create tab looks like this:

![image](https://camo.githubusercontent.com/965b83ef91e0ffc9b0cf70a4bf288ecbe5694b35af39ca830b8a5ddd52b95801/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f75694372656174652e706e67)

-   `Loc Me` - Creates a fromObj per object selected. Supports most components.
-   Mid Point - Creates midPoint loc based on selection
-   `AttachPoint` - Creates an attach point via rayCast follicle and a fromObj loc to go with it.
-   `Closest Point` - Creates closestPoint loc with the first object in selection being the source.
-   `Closest Target` - Creates closestTarget loc with the first object in selection being the source.
-   `RayCast` - Single on surface loc cast. For more options see the Ray create menu in TD mode or the cgmMarking Menu.

**Update**

-   `Self` - For each item you have selected, will update it if a loc, will match it if it has a cgmMatchTarget
-   `Target` - For each item you have selected will update their cgmMatchTarget. If that target is a loc, will upate it as such.
-   `Buffer` - Updates any objects in your buffer. If your buffer is empty, it gave your index finger a bit of exercise.

### Marking Menu

The marking menu is designed to make most locinator functionality within a single button press. In most menus it's in the root radial.

If you mouse over that you should get something like this:

![image](https://camo.githubusercontent.com/0ba100501f4cf67c417c91e2b5475becb17918d04dfe39a2a9e940f37f0515f0/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d526f6f742e706e67)

Let's dig in!

* * * * *

**Loc(N)**

This is our creation section. We can create all our differnent locator types here.

![image](https://camo.githubusercontent.com/0ba100501f4cf67c417c91e2b5475becb17918d04dfe39a2a9e940f37f0515f0/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d526f6f742e706e67)

-   `Me` (N) - Creates a fromObj per object/component selected. Supports most components.
-   `Closest Point` (NW) - Creates closestPoint loc with the first object in selection being the source.
-   `Closest Target` (W) - Creates closestTarget loc with the first object in selection being the source.
-   `Mid Point` (SW) - Creates midPoint loc based on selection
-   `RayCast` (SE) - Single on surface loc cast. For more options see the Ray create menu in TD mode or the cgmMarking Menu.
-   `AttachPoint` (E) - Creates an attach point via rayCast follicle and a fromObj loc to go with it.
-   `World Center` (S) - self explanatory

* * * * *

**UI(NW)**

Opens the ui. That's all.

Baking(NE,E,SE)

We covered Baking in general in the UI section. You can access most of those same features in the marking menu.

* * * * *

**Bake Range(NE)**

![image](https://camo.githubusercontent.com/d171d3889fe90304a07de2b6ce4f53b678803e895160e9130d27922ec143f19a/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d42616b6552616e67652e706e67)

-   `Selected` - Selected timeline range
-   `Slider`- Entire slider
-   `Scene`- yup.

* * * * *

**Bake Direction(E)**

Directional baking

![image](https://camo.githubusercontent.com/7037d5d5970fe6eaa766752f8cc76525373f9c59781e1e2325dcff7bac0ac4d1/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d42616b65446972656374696f6e2e706e67)

-   `Forward` - Bake after current frame  
    -   `Slider`- Entire slider
    -   `Scene`- yup.

-   `Back` - Bake before current frame  
    -   `Slider`- Entire slider
    -   `Scene`- yup.

-   `Combined` - Combine the key indices of both and key on those intervals.

* * * * *

**Bake by...?(SE)**

This is for changing our options. of the keys of the source or the loc, or both. You can also change the by frame options.

![image](https://camo.githubusercontent.com/a0194c6d9475ef6a03a4583680a8e99c0154f9508f5df6f5e051eeafcb4db590/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d42616b6542792e706e67)

-   `loc` - Use the keys of the locator
-   `source` - Use the keys of the source
-   `combine` - Use the combined keys of both. For example, if you have a keys on 10,20,30 on the hand and 21-26 on the locator. You'll get 10,20,21,22,23,24,25,26,30 on the bake.
-   `frames` - Use the key frames only.
-   `twos` - Bake by twos
-   `threes` - Bake by threes

* * * * *

#### Utils(W)

![image](https://camo.githubusercontent.com/f0bf44e63657a58ee5fecc2fca42bfefc23e72e3a2f20aa1533e52d059ddaf6e/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d5574696c732e706e67)

-   `Tag to last as cgmMatchTarget` - Tag any objects to a locator or another objects as their match targets
-   `Clear match target data` - removes the attributes used for our purposes
-   `Report` - gives a rundown on out your selected is seen by the locinator system
-   `Help` - WIP

#### Match(S)

![image](https://camo.githubusercontent.com/f0bf44e63657a58ee5fecc2fca42bfefc23e72e3a2f20aa1533e52d059ddaf6e/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d6d5574696c732e706e67)

-   `Self` - For each item you have selected, will update it if a loc, will match it if it has a cgmMatchTarget
-   `Target` - For each item you have selected will update their cgmMatchTarget. If that target is a loc, will upate it as such.
-   `Buffer` - Updates any objects in your buffer. If your buffer is empty, it gave your index finger a bit of exercise.

* * * * *

### Tutorials

#### Match Buffer

Sometimes you wanna update stuff regardless of what you have selected. That is what the match buffer is for. You can access it via `buffers>match` where you will find several options. More on that in a moment.

![image](https://camo.githubusercontent.com/8ceb7c6f30b4568f02041d98ef413e8269e5283d33bcc7bb1c4eb6a5b3d33c17/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f736e61704d617463682e706e67)

1.  Select what you want to buffer to match update
2.  `cgmMM> buffers> match> define`
3.  Select whatever or nothing
4.  `cgmMM>snap>match>buffer`
5.  Updates buffer objects regardless of selection

The way this buffer works is via an optionVariable in maya which is cool in that it is maintained between maya sessions but not so great as data is stored by strings. With that in mind, let us look at the rest of the buffer menu items.

![image](https://camo.githubusercontent.com/9a8a742c7f4f59d25d1b2d830a213c9f1917f70288b019df651956f081a3e1b9/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6c6f635f6d617463684275666665722e706e67)

-   **Define** - Define your presently selected objects as the match buffer. It is an ordered list
-   **Add Selected** - Append to the list
-   **Remove Selected** - Remove from the list
-   **Report** - Reports what is stored in the script editor
-   **Select Members** - Select your buffer objects
-   **Clear** - Wipe the buffer

#### attachPoint Loc Setup

This is most handy for a fast and dirty snap to point that tracks another surface you want to follow. Like if you wanted a point on a sword or a character hip to come back to without a constraint setup.

> **tip**
>
> This concept is also demoed in the video in the overview: Overview\_

**How might we do this?**

1.  Select the control or object you wanna track to a mesh (skinned or not)
2.  `cgmMM> Locinator> Loc> Attach Point` - A fromObj locator is created and a rayCast context will begin.
3.  Press your mouse down on the surface you want to attach to and you will see a locator start dragging on thesurface, when it is where you wanted it, release.
4.  A follicle will be created at that point and your new loc will be parented to that follicle.

Now, whenever you want to snap to that point, just select your original control and `cgmMM> Locinator> Match> Self` OR `cgmMM> Snap> Match> Self`.

You can also bake that tracking over time using the baking menu in Locinator.

> **tip**
>
> Do not loc a skinned object and expect your loc to track. Track a point on that object and you are fine. It attempts to find the nonintermediate object to track but there may be bugs.

* * * * *

### Concepts

-   **Locator modes**  
    -   **fromObj** - Locator is created that matches it's source object so that they may be snapped back and forth between them. May be component or transfom
    -   **midPoint** - Midpoint of specified targets. Targets may be transforms or components. If one target is specified, it updates to the boundingbox center of the target, otherwise it updates to the midpoint of the stored targets
    -   **closestPoint** - Closest point on the surface of the targets to the source. Targets may be curves, nurbs or mesh
    -   **closestTarget** - Closest transform or component target to the source
    -   **rayCast** - Created by casting a ray at a surface. Creation data is stored for updating.
    -   **attachPoint** - Ease of use setup for having a match target that tracks another object.

-   **Updateable loc** - Information is stored on a loc at creation that allows it be recreated. When you have a loc selected that has been created with locinator you may press Locinator\>match and it will update the locator to it's new position and rotation (if applicable)
-   **Source** - This is the creation target of a given loc.
-   **Matching** - An object may have only one cgmMatchTarget. When you create a loc from an object, this relationship is automatically setup. What this means is that if you have an object selected and select `Locinator>Match`, the object will snap to it's match target based on your match mode options.
-   **Baking** - When you want to match either a loc or a source object over time. There are several modes. See below.
-   **OptionVar** - OptionVars are a maya preference variable that you can store data to. They are a handy way of storing preferences and options between multiple guis. We use a lot of them.
-   **Match Buffer** - Buffers are something we use in most of our uis. They're a way of specifying objects to do other stuff to without a gui or selection required.
-   **Match Mode Options**  
    -   **point** - Only snap position
    -   **orient** - Only rotation
    -   **point/orient** - both

-   **cgmMarkingMenu** - Root for this for our purposes. More info here. Abbreviating as cgmMM.

* * * * *

mrsPoser
--------

...

* * * * *

AnimDraw
--------

...

* * * * *

AnimFilterTool
--------------

...

* * * * *

MocapBakeTool
-------------

...

* * * * *

SimChain
--------

...
