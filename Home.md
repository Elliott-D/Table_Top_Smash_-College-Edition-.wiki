 # Welcome to the Tabletop Smash College Edition Wiki!

 Hello world! I am Elliott and I'm aspiring to become a game designer!

 # DAY 1 (9/4/2025) 
I have laid the groundwork for my grand project (Tabletop Smash), this idea first came to me at home as a simple 3-D game idea I could practice my skills with. I have decided to make another version of that project at college to quickly develop a fun "bite sized" game with PVP and PVE elements. 

I started it off with a simple cube and plane as a placeholder player & platform, later on all I need is to add basic movement (WASD) and as a challenge the first main mechanic of the game: bottomless pitfalls!

# Day 7 (9/11/2025)
(Sorry for the gap, I was busy with other subjects in college)

Final Project Progress: Currently my Unity Editor is processing version (QUICK UPDATE I CLICKED THE PROJECT TOO MANY TIMES AND MADE MULTIPLE   
UNITIES)

> Good news my final project's file (also a Unity 6 version) had successfully been ported from HP to Mac, in shorter words I can work on this project on different devices with the help of a USB)

> I am currently making huge progress with the Flappy Bird/Frappy Bird project I have been tasked with, all thanks to "The Unity Tutorial for Complete Beginners" YouTube video by 'Game Maker's Toolkit': https://www.youtube.com/watch?v=XtQMytORBmM

# Day 8 (9/12/2025)
**Frappy Bird Highs and Lows**

Using Mark's video I made further progress in finishing my Frappy Bird project. I successfully made it to the 35:10 mark of the video (https://youtu.be/XtQMytORBmM?t=2110); However there is a "slight" problem with the code regarding one of it's most essential methods. 

> For some reason, the program does not recognize "GetComponent"; UPDATE I simply had to read the script carefully and differentiate "FindGameObjectsWithTag" from "FindGameObjectWithTag" (a time consuming price of over relying on TAB without looking at whats automatically guessed), after that the code works as in the video.

> It's 10:52PM right now and a little while ago, I built my first game (Frappy Bird)! Although it is now an executable on my computer, there is still room for improvement: I will need add a menu screen so the player won't be thrown into the chaos unprepared, I will then add a 'dead zone' for the player so the game will end if the player falls out of bounds, and cease the score counter to avoid a bug where the player's uncontrolled body can still gain points by flying between the pipes after receiving the game over screen.

# Day 15 (9/19/2025)
**Getting the Hang of Things**

Yesterday I have created an alternative version of TableTop Smash, a 2D edition to get used to simple mechanics.

# Day 18 (9/22/2025)
**The Final Touches of Frappy Bird**

At this late hour of 10PM I am adding additional features to Frappy Bird before submitting it on Thursday;
Sorry for not making any updates regarding TableTop Smash, I have been more focused on Frappy Bird before it's deadline arrives.
I plan to make VERY small updates to the "Final" Game just to keep things at the similar level of polish as Frappy Bird.

# Day 20 (9/24/2025)
**Minimal Gameplay, Burnt Time, and a future for better projects**

Once again, its almost 10PM (9:42PM as of typing) and Frappy Bird is incomplete despite a necessary bug fix.

While I have successfully programmed/updated a boolean condition within the Middle Script, it was not before going through various methods which I thought were smarter approaches to the problem. 

- First I tackled the score on the player's script, I wondered how I could make an updating integer suddenly freeze (or become a constant value) mid gameplay, the result didn't work as I accidentally made the pipes un-spawnable after restarting.

- Then I decided to connect multiple scripts together similar to how the MiddleScript read the LogicScript, only to get lost in my own spaghetti code.

- Unfortunately, I then thought it was a good idea to transform the middle empty game object into a prefab. This was an attempt to use a public game object slot to drag an asset into the script (just like the game over scene). After getting frustrated with trying to connect it from prefab view of the pipes, I deleted the middle game object and then got up from my desk with regret after trying to undo the action. 

I had to rebuild the empty object from scratch.

After all of these attempts I finally had a bright idea of updating a boolean condition within the MiddleScript that was responsible for the scoring in the first place. Pairing the program with the birdScript, the player could no longer score while in game over.

Due to my tendencies of doing things last minute, I don't have enough time to add more features beside the title screen once I am done. This project could have been more polished if I cared for it more frequently, I now worry if I keep developing games at the same rate it would take months if not seasons for a single (small) game to be finished.

However, there is still room for improvement. During this exercise for instance, I am getting more aquatinted with Unity's strengths and weaknesses as I go along. The more I play around with Unity whether it is through worthy progress (finding a good solution) or running in circles (procrastinating or going through trail & error) I will learn about myself and the inner workings of this game engine. If retain faith in myself, I will become a better developer, in and out of my beloved field, and make a good impact once everything falls into place.