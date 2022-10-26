# **Entry 1:** 
On the first day of Dev Class, my teacher gave to me...

Background on the class

Access to computers

Linked-In presentations

Info on his job

One Journal Entry

Access to O'Reilly

One Facebook lecture

NIST information

Syllabus descriptions

Requirements for games

...and a lesson all about VR!

In all seriousness, I knew about most of what we learned the first class already, so it was mainly just a refresher to me. However, the interesting thing to me was that Professor Simon Su (I don't know what to call him) says that he mostly plays 2D games despite the fact that he mainly works with VR technology. That's a very interesting dichotomy. He told us about an interesting technology that's sort of like a CG studio or something like that (I cannot remember the name), except it's a form of VR technology that US Soldiers use for training. It's interesting how many more types of VR exist than we see discussed in the context of video games, as well as how long Virtual Reality technology has been in the works. Simon said he had been researching simulation sickness for over 20 years, which is really interesting to think about, since it's really only been in the public discourse for the last 5-7 years or so. It makes me wonder if Oculus was really as revolutionary as some people think it is.

However, the main thing I was thinking about during the first class was what type of game I was going to make for the class, and luckily, I already had an idea for it by the end of class.

----------------------------------------------------------------------------------------------------------------------------------------------

# **Entry 2:**

## _CamMove Script_

I wrote my first working C# script! I'm so excited. Now I can use the mouse to move the camera left and right. I learned that Unity has two different input managers. There's the legacy method in which you have to write the code out, and the new input manager package that has more of a drag and drop interface that results in generated code. I was struggling to get the camera working using the old one at first since I am horrendous at coding, but I ended up having more trouble with the new one, since I couldn't seem to find an option to have mouse movement as an input. Because of this, I ended up switching back to the old method, which took a little while to do since Unity hides the setting to do that in an obscure settings menu. I had to restart my script from scratch a few times because switching between the input methods breaks the code, which was very annoying. However, after much trial and error, I eventually figured out how to get the mouse movement working with the legacy input method. The best advice I got from someone was to read code like a sentence, and that caused it to make a lot more sense for me.

I used a couple resources to get the script to work. In each journal entry, I'll try to include every source I use to do things.
### **Sources:**

  -The basic outline of the code was lifted from this wonderful video: https://www.youtube.com/watch?v=zVX9-c_aZVg

  -I read through the Unity documentation for Transforms to learn what the different functions did: https://docs.unity3d.com/ScriptReference/Transform.html

  -I only found this video (and channel) after I finished my script, but this is an excellent introduction to Unity's new input system:  https://youtu.be/m5WsmlEOFiA
    [This channel, SamYam, is a goldmine of information. She has a full playlist of 38 videos dedicated to **just** the new input system. https://www.youtube.com/playlist?list=PLKUARkaoYQT2nKuWy0mKwYURe2roBGJdr]

  -I had a little bit of help from some programmer friends of mine to understand the syntax.

There are a few questions I still have about parts of the code. I will also be sure to include every question I have in these journal entries.

### **Questions:**
  1. What is the f at the end of the float?
  2. What exactly does [SerializeField] do?
  3. Why does the string in Get Axis work?
  4. Why _positionX have a value when I didn't give it one?

Overall I'm happy I was able to figure out how to make this script work. I'll likely have to redo parts of this script, since it'll probably be better to map the camera controls to the A and D keys (a point and click game where the mouse moves the camera will be very uncomfortable to play). However, I feel like if I can make one script, I can certainly make more. I'm excited to make more. I will see Rig Config through to the end.

----------------------------------------------------------------------------------------------------------------------------------------------
# **Entry 3:**
I wasn't able to do any work for this class last week, so instead of writing a journal entry for it, I'll dedicate this one to discussing my plan for this week, and in the next entry, I'll reflect on what I was able to accomplish and how.

### The goals for this week include:
 -Remapping camera controls to "A" and "D" keys.

 -Create and import a mouse cursor

 -Create script for mouse movement

 -Catch up on my assignments/journal entries.


I will also try to:
 -Make prototype art assets of a desk/dresser.

----------------------------------------------------------------------------------------------------------------------------------------------
# **Entry 4:**
I am very late to writing this because I was struggling with my animation class. I'm looking into solutions on that front so I should hopefully get more consistent work done on Rig Config. Either way, I'm probably not gonna make these journal entries a weekly thing. Although it'll probably affect my grade, I think it'd be more beneficial to me if I write them each time I make some progress on the game or have a plan for what I'm working on next. If anything, I'll probably stagger between writing weekly plans and code reflections. Anyway, on with this journal entry.


## **_CamMove_**

I rewrote this script so that the camera pans to the left when pressing the "A" key and right when pressing the "D" key. This was a fairly straightforward change, but I got a little stuck when I was trying to use the same variables to do different things. I ended up finding some references on the Unity Answer forums. I was also a little confused because the solution I found was to make a Vector3, but I didn't know I could assign a name to a Vector3. 

### **Sources:**

   -[Keyboard Camera Movement] Unity Answer by fredzh
     https://answers.unity.com/questions/548794/how-to-move-a-camera-only-using-the-arrow-keys.html

   -[KeyCodes]
    https://docs.unity3d.com/ScriptReference/KeyCode.html
  
   -[Clamp On X Axis] Stack Overflow Answer by Steven Mills
     https://stackoverflow.com/questions/16031087/clamp-x-position-of-object-in-unity-3d

 ### **Questions:**

   _1. Why can I make a Vector3 a local variable?_

       A. I'm not exactly making it a variable, but I can assign a name to a Vector 3. 

   _2. Why can't I directly clamp the X axis when I use a key input, but I can when I use the mouse?_

       A. I'm not too sure why this is the case, but I believe the reason is because I was clamping the variable `_positionX` for the mouse-based CamMove script, but I didn't use that variable in the key-based script.

## **_CursorControl script_**

I made my second script, and I feel like I'm starting to develop a workflow. I can now move a custom mouse cursor in game! I made the cursor in Inkscape and exported it in a couple different formats. I originally tried to export it as a .svg file, but Unity didn't seem to support that file type for a cursor, so I instead made a .png version and that seemed to work better. It took me a bit of time to get the cursor to be the right size, but I eventually was able to settle on 47 x 50 pixels. I will undoubtedly need to remake the default cursor, but I think it should work fine for the prototype. 

I did run into some difficulty getting the cursor to work as intended. I initially ran the cursor in the `Update()` method, but that caused the cursor to flicker since its position changed each frame. I switched it to the ``Start()`` method, which made it work. 

Once I was able to get the cursor working, I still was getting some errors in the console, so I spent a bit of time debugging those. For the most part, the issues lied with settings in the engine rather than issues with my code, so now I know to be mindful of that.

I did meet a guy named Kurt Dekker in the Unity forums who may be a very good resource if I'm really stuck on a certain issue. 

Overall, I think the `CursorControl` is in a decent starting position. The only issue I will probably have to address is that the cursor can still move outside of the view of the screen, which may cause problems later on. For now though, it's a minor issue I'll come back to. The bigger priority will be to add a way to switch between cursors when hovering over selectable objects. I will have to make more cursors.


### **Sources:**

  -[Mouse Code V2]
    How To Change The Cursor In Unity! [Unity3D 2019 Beginner Tutorial] by OXMOND Tutorials
     https://www.youtube.com/watch?v=W4SE0_cfAqc
  
  -[Starting point for Mouse Code]
    Custom 2D Cursors in Unity by Nomical Games
     https://www.youtube.com/watch?v=9IQ8riuiG2c
  
  -[Learning what Camera.ScreenToWorldPoint does]
    https://docs.unity3d.com/ScriptReference/Camera.ScreenToWorldPoint.html
  
  -[Good Explanation of Screen and World Space]
    Reddit Answer by Zeroto
     https://www.reddit.com/r/Unity3D/comments/2b4k88/what_exactly_is_world_space_and_screen_space/
 
  -[Texture2D class explanation]
    https://docs.unity3d.com/ScriptReference/Texture2D.html

### **Questions:**

 _1. What is the difference between screen space and world space?_
          
          Answer: Screen space is what is viewable on the screen; world space is the world in which the game takes place.
                  Screen position is a Vector2; World Position is a Vector3

 _2. What is the difference between a .png and a .bmp?_
              
              Answer: A PNG is compressed and lossless, whereas a BMP is uncompressed and lossless.
                  BMP renders each individual pixel, whereas a PNG compresses them into a single image. BMPs are larger than PNGs as a result of this.


### **Errors/Solutions**

From now on in these journal entries, I'm gonna be documenting my debugging process in the Errors/Solutions sections. Once I finish the prototype of the game, I will compile all of these into a spreadsheet so that if I ever run into these issues in the future, I will be able to easily search them up.
  
  **1> NullReferenceException: Object reference not set to an instance of an object**
  
        Problem: Says that and object on line 20 is null. Not sure which one it is.
        Cause: Accidentally tagged the Main Camera as a Player. 
  
   **FIX: Tag Main Camera as Main Camera**
 
  Good Nullref Fix Comment by Kurt Dekker: https://forum.unity.com/threads/why-do-my-music-ignore-the-sliders.993849/#post-6453695
         Here's a blog post he made on it: http://plbm.com/?p=221
 

-------------------------



  
  **2> Invalid texture used for cursor - check importer settings or texture creation.
        Texture must be RGBA32, readable, have alphaIsTransparency enabled and have no mip chain.**
   
        Problem: I get a warning in the console upon running the game that an invalid texture is used for the cursor. I can still run the game with no hassle, but it's very annoying.

        Cause: The Import Settings for CurseYou.png has the texture type set to "Sprite (2D and UI)".
    
    
   **FIX: Set texture type of sprite to Cursor.**

       [Source-- Answer by ArchVen]: https://forum.unity.com/threads/invalid-texture-used-for-cursor-check-importer-settings-warning-spam-since-unity-5-4-update.435004/]


# ENTRY 5
##  TODO
- Make a context-based Cursor design
- Make selectable objects

### FIX LATER
- Lock the cursor in the screen space, it currently can move out of the bounds of the screen.
-------------

# ENTRY 6
Relatively short one today.
The Midterm was due Thursday last week, so I spent most of my time on that. The task was to essentially create a design document for my game. This wasn't particularly enjoyable to work on, but I think it's definitely a necessary part of the development process. If it had been up to me, though, I would've done this project just a little bit later into development, perhaps once I had a working prototype with a base level of features. I spent the last several weeks writing most of the design doc during class. In fact, I adapted most of it from my Assignment 2, which helped accelerate my progress on writing it. The week before the midterm was due, I figured I had done most of the hard work, however since it was my first time doing a project like this I underestimated the amount of time it would take for me to do certain things. I presumed that I just had to add and edit a few sentences here and there, format the document, and add in some visuals.  While that list seemed relatively straightforward to me at the time, it clearly was not. 

Because Rig config is both simple in its design and rather unorthodox in its narrative presentation, to me its design document didn’t appear as thorough or as “feature complete” as a more traditional game. So to compensate for this I wanted to include some prototype visuals of the game and footage of a playable build. However this took longer than expected for several reasons.

First, I knew what kind of art style I wanted the game to have, as well as where I took creative inspiration from. I decided to make some mood boards that compiled all these artistic influences into one place in order to both describe the visual style of Sewertown, and to ground my vision for the game. I spent a while gathering the images and formatting them. I felt that this was essential to representing the “core” of the game, so it took a lot more of my time than I anticipated.

Second, although I had basic camera and mouse movement implemented, I wanted to include some prototypes of visual assets as well.  I didn’t want to spend time looking for pre-existing images that wouldn’t quite fit the aesthetic I was going for, so I elected to make them from scratch using my graphics tablet.  However because I wasn’t experienced with drawing digital art, I had an unreliable production workflow since the process of drawing certain objects was unclear to me. I learned by doing, but it took time I had not anticipated.

Finally, my brain is an excellent artist, but I am not. As a result, as I continued in this process, I was regularly distracted and sabotaged by my own internal creative monologue that kept noticing features and realizing things that could be added. Unfortunately they could not be added quickly or to my satisfaction, leading me to an endless rabbit hole of attempts to hurry up and finish that followed me until I finally submitted it a couple days past the due date.

I have to admit, even at this point with the project submitted, I’m not fully content that I achieved all I intended to in this project. For example, if there had been more time I would have delved further into various areas, such as a discussion about the inspirations for and assemblies of the computers and various win states of the game. But I guess the most telling takeaway from this experience is that I would like to continue working on it, even though the assignment was technically fulfilled.

Next entry will be a more traditional development update.