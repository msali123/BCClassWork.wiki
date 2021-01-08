# mrsAnimate

Last Updated: 04.22.2019

## Overview

![image](https://camo.githubusercontent.com/6a26ed0ece3bd07bbb9bbf6c452b8bea4e8c55058b9adc68da20bc9c1c8c0e09/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f7669645f312e504e47)

Until we get embeded video sorted. Please use this link: <https://player.vimeo.com/video/271510677>

mrsAnimate is the new animation ui for use with MRS rigged assets.

**What can I do with it?**

- Contextually work with parts of a rig
- Mirror
- Tween
- Space switch
- Change settings

---

## Accessing

1.  **UI**

    - Top cgm menu - `CGM> MRS > mrsAnimate`

2.  **Python**

```guess
import cgm
cgm.core.mrs.Animate.ui()
```

---

## Terminology

- `Proxy Rig` - Rig without a final mesh for fast prototype work
- `Puppet` - Our name for the root node that is has the wiring to the rest of the components nodes and features of a character or asset.
- `Module/Part` - The module unit of a puppet. Be it a hand, arm, leg or whatever
- `ControlTypes`

  > - `Main` - Main controls of a module
  > - `Sub` - Sub controls of a module. May be hidden
  > - `Direct` - Per joint controls. May be hidden.

- `Space Pivots(Pivots)` - This is our solution for having easily constrainable spaces that change scene by scene. They are a space option for space switching.

---

## Menu

If you open the ui, you should see something like this:

![image](https://camo.githubusercontent.com/e6449b7ede24ed4c116f90043b78e38f274bc44b41b3d08ce0d8d564e8ec1442/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f626173652e706e67)

The UI has two main parts. The top menu and the tab section.

The top menu is where we can set options, switch and do basic snapping

---

### Options

- `Dock` - Dock the ui to the side of the maya ui

---

### Switch

See [section in DynamicParentTool](dynparenttool.html#switch)

---

### Snap

See [section in Snap](snaptools.html)

---

## MRS Tab

To start MRS is the only really new section.

> **note**
>
> Some tabs just mirror sections other places.
>
> - [Anim tab](toolbox.html#anim-tab)
> - [Settings tab](toolbox.html#settings-tab)

---

### Context

Context is the ability to modify what part or parts of the rig you are working with in the ui. There are two types of context currently.

1.  Selection
2.  Time

![image](https://camo.githubusercontent.com/283d1c2daf4b6695559363d862756fcbe2b1f4718ff4e7a89e46de57f3f939fc/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f636f6e746578742e706e67)

---

#### Selection

- **ctrl** - We only care about the current controls selected.
- **part** - Dealing with the module of the current control. For example if you have a wrist selected, you'd be in that arm's context.
- **puppet** - The entire character of whatever controls you have selected
- **scene** - All mrs assets in scene
- options
  - **[] core** - NEW | this tells the systems to use the core control lists in context. This can speed up some functions when you don't need all the tertiary controls included.
  - **[] children** - Also include any children of the base context
  - **[] siblings** - Include any siblings of of the base context. A sibling of a finger for example would be the other fingers
  - **[] mirror** - Include mirror modules,controls in the context as well

---

#### Time

Time context was added in Feburary 2019 and is still in testing. There are a couple of things to think about regarding this. Time context means that with our selection context in mind, do whatever action over time based on that selected context.

Time context functions affect most calls:

- Space switching
- IK/FK switching
- Mirroring

**Keys**

- `each` - Act on each time contextual part based on it's own keys
- `combined` - Combine the keys in context
- `Q` - Report on context in the script editor

**Mode**

- `<-` - Previous | All before
- `|<` - Last | Last key
- `^` - Current | Current frame
- `|--|` - Bookend | Last and Next. Includes current if there is a key there.
- `>|` - Next | Next key
- `->` - Forward | All ahead
- `[]` - Slider | All on the slider
- `sel` - Selected | Work off selected timeline

---

### Anim

![image](https://camo.githubusercontent.com/8517c7664e7c26759a42a492a7f71db12941a0ed4f2beb80c31226b18c8b89b2/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f616e696d2e706e67)

> **tip**
>
> Remember, all the buttons take into account your context. Not only the controls you have selected.

- `<<` - Go to the previous key in context
- `key` - Key at current frame in context
- `bKey` - Breakdown key ....
- `>>` - Go to the next key in context
- `delete` - Delete current key
- `Push` - Push current values to the time context

---

#### Select

Select by control type.

- `fk` - FK controls in context
- `ik` - IK ...
- `ikEnd` - IK ends...
- `seg` - segment handles ...
- `direct` - direct controls ...
- `all` - all of them ...

---

#### Reset

Reset controls in context.

- `fk` - FK controls in context
- `ik` - IK ...
- `ikEnd` - IK ends...
- `seg` - segment handles ...
- `direct` - direct controls ...
- `all` - all of them ...

---

### Tween

![image](https://camo.githubusercontent.com/efee0a4898f294a3b795fd185d703e4b2191062fe0f40a7a12eabe4a3121513e/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f747765656e2e706e67)

- `Reset` - Resets controls in in context. Zero is on the right. WARNING - this is slow.
- `Tween` - Typical tweening between poses
- `Drag` - Using [Morgan Loomis'](http://morganloomis.com/) great ml_breakdownDragger in context
- `[ .00 ]` - Set the amount for the next row
- `<<` - Push towards the previous key in context by the amount in the row above
- `avg` - .5 contextual average in context
- `>>` - Push towards the next key...

---

### Hold

![image](https://camo.githubusercontent.com/d09f81f6901ab3ac86b280c1361f031236142a5a3fb0cc16cd357509c38e8f8c/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f686f6c642e706e67)

Using Morgan Loomis' \_ ml_hold in context - [Morgan's docs](http://morganloomis.com/tool/ml_hold/)

---

### Mirror

![image](https://camo.githubusercontent.com/7f3eb8b370b8693f6a7217e97e3d822c4cf26363d5de452b662d1ca9258b1f1f/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f6d6972726f722e706e67)

- `push` - Push the first control's contextual side to the other
- `pull` - Pull the first control's opposite side to itself
- `flip` - Flip the pose contextually
- `symLeft` - Make symetrical to the left side regardless of selection
- `symRight` - Make symetrical to the right side regardless of selection
- `select` - Select contextual mirror
- `animFlip` - Overrides time context and pushes all in context to `r9Anim.MirrorHierarchy.mirrorData`

---

### Switch

![image](https://camo.githubusercontent.com/ef56efbd8c0e1333df7b217b2ce7b3474efa54cccb0f6eeb20ba3fe7c42d083f/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f7377697463682e706e67)

- `FKsnap` - Snap to fk mode for all modules in context
- `FKOn` - Turn on fk mode for all modules in context
- `IKsnap` - Snap to ik mode for all modules in context
- `IKforce` - Snap to ik mode then force handles to snap as well to make sure they match. Experimental
- `IKOn` - Turn on ik mode for all modules in context

---

#### Aim

> **tip**
>
> Only the head module currently supports this kind of aim setup

- `on` - Turn on aim mode for all modules in context
- `off` - Turn off aim mode...
- `toFK` - Snap to fk from aim setup...
- `toIK` - Snap to ik from aim setup...
- `Snap` - Snap to to aim mode

---

### Settings

![image](https://camo.githubusercontent.com/227d3374cd0eb9c85b8e7238aa2cf39fada13d2a3e14aac630b0b82028463222/687474703a2f2f6d7273646f63732e63676d6f6e6173746572792e636f6d2f5f696d616765732f6d7273416e696d6174655f73657474696e67732e706e67)

Module settings

- `visSub` - Hide/show sub controls in context
- `visDirect` - Hide/show direct controls in context
- `visRoot` - Hide/show root controls in context

Puppet settings

- `skeleton` - hide/lock/on joints for all puppets in context
- `geo` - hide/lock/on geo for all puppets in context
- `proxy` - hide/lock/on proxy geo for all puppets in context

---

## Updates

We try to keep this updated with big feature adds to see how it's changed over time.

### 2019

#### April

- `core` | new context | Added new option for more speed increases. Uses a truncated list of controls in context- roots, fk/ik, segments and ignores space pivots and other extra controls
- **animFlip** | added direct push to red9's anim flip
- **Context rewrite** | Took a few days and completely rewrote how context and tim context work to get more speed in the system. This entails a new shared global mrs anim cache so that where possible data is called and buffered rather than reaquired every button press.
- **Push** | Added value push function

#### February

- **Time Context** | first implementation
