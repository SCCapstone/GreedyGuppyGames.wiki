personal repo: https://github.com/SCCapstone/m3-unit220 

### Sep 6, 2020:

I added my picture and information to the About Us page, made a custom sidebar for the wiki, and updated the home page with links to other pages. I also watched the design process lecture and created a user persona with 4 stories. Then, I followed along with the first episode of a Unity tutorial for making 3D tower defense games. Lastly, during our team meeting, I collected everybody's personas and organized them onto the wiki. 

### Sep 13, 2020:

I created 5 maps in Unity. The first is a blank slate to easily construct more complex maps on, second an easy mode/prop showcase map, third a "challenge mode" map that is very difficult, fourth a map that showcases the power of AoE tower design, and fifth a medium difficulty map that showcases the power of turrets with projectile penetration. 

### Sep 20, 2020:

I continued to follow a unity tutorial. I created waypoints and enemies to follow them. I then created a few C# scripts to track the waypoints and have the enemies follow them to the end of the map's path. Next, I created a virtual game master script who controls when and how many enemies spawn. Lastly, I created a basic countdown timer and added it to the UI to show the player when the next wave is going to spawn. 

### Sep 27, 2020:

I created the settings screen for the design mockup, wrote design descriptions for each enemy unit, and collected the colors we had chosen to use into 3 distinct color palettes (one for humans, one for aliens, and one for the UI). I've also continued working on my personal project. I've created turrets that have a range of tracking that follows the first enemy to come into said range until it leaves, then they move to the next to have entered. I've also made a bullet that is fired out of the tower and targets an enemy. Once the bullet reaches the enemy it is destroyed in a small particle effect and kills the enemy. Then I wrote a script that causes nodes to light up when moused over and allows the building of turrets on any node. Next, I added a Build Manager script that controls where you can build towers and blocks you from overlapping them. Lastly, I've created a script that adds a shop to the bottom of the screen that displays different turret icons. This shop allows players to click on which turret they want to buy and then place.

### Oct 4, 2020:

This week I added an economy to my game where enemies give money when killed and towers require money to build. I also worked on the UI and it now shows your money, lives (hull integrity), the cost of turrets, and a color for when you try to buy a turret you can't afford. I've also added a particle effect when you build turrets. Lives functionality was also added (making the lives UI element actually function). Lastly, I added a game over screen that pops up when the player runs out of lives. The screen shows how many waves the player survived (a score) and prompts them to try again or to quit the game. The game now has a fail state (losing all of our lives) and a win condition (getting a high score). 

### Oct 11, 2020:

Tweaked minor elements of the game such as lowering starting money, increasing wave timers, and adding collision to the static props so that you cannot build on them. I then created builds of the game for both windows and browsers (chrome, firefox, edge, and opera). Lastly, I created a video of my demo for the research milestone. The repo for the research project can be found here https://github.com/SCCapstone/m3-unit220

### Oct 18, 2020:

I helped organize how our code will look by helping with the architecture milestone. 

### Oct 25, 2020:

Helped with the source control milestone and made sure I was on the same version of Unity as everyone else. Learned how to resolve a merge conflict on github, which I had previously never done. 

### Nov 1, 2020:

Met with the team during our regular time and discussed the Ethical, Legal, and Security Considerations milestone. I wrote the Ethical concerns section of the wiki. 

### Nov 8, 2020:

Met with the team and got assigned to change the way bullets behave, adding dumbfire support. I added support for dumbfire and also found that to fully add this we also need to change the way we handle hit detection. I am now moving to work on that. 

### Nov 15, 2020:

Went to the team meeting and discussed a bug I was having in unity with the rest of the team (my towers are invisible, only on my machine). Made progress in troubleshooting the issue but it still isn't solved. I've also been working on hit detection more. I've moved our bullet's hit detection over to using colliders as opposed to the previous distance-based system. This also means that bullets no longer fly through the map and into the void if they miss their target.

### Nov 22, 2020:

I fixed the cannon shot so it collides properly. I also made it so turrets will target the enemy closest to the end of the track. 

### Nov 22, 2020:

I created and added sprites for all currently implemented towers. 

### Jan 17, 2021:

Met with the team and help decide on what features we needed for beta. Was assigned to behavior and unit testing.

### Jan 24, 2021: 

Started working on unit testing, letting Jacob handle most of the behavioral testing. I set up unity's test runner and wrote a sample test that checks the damage a bullet deals. 

### Jan 31, 2021:

Learned more about edit mode tests in unity (where unit tests are run) and wrote another test. Realized that the initial test was written incorrectly as Monobehavior classes require a workaround to test properly. Implemented the workaround and wrote a test that sees if enemies can take damage. Also added the Testing section to the project readme file. Worked with the rest of the team to get master ready for the testing release and then shipped. 

### Feb 7, 2021:

Began working on the drone enemy. We've been having trouble with merge conflicts so I also tried to help figure those out as well. Ran into an issue where the drone enemy required Chris to do some extra work on his end so while I wait for that I've started making other levels. Started level 2 (called Medium in scenes).

### Feb 14, 2021:

Started working on the flame tower and level two. Finished creating the drone enemy.

### Feb 21, 2021:

Reworked how the particle system for the flame tower worked. Also animated the drone enemy (it didn't have animations before). Finished creating level two.

### Feb 28, 2021:

Finished the flame tower to meet beta requirements. Will probably go back and improve the DOT effect. Helped meet with the team and finish up the beta build.

### March 7, 2021:

Created a google survey to gather feedback from beta testers.

### March 14, 2021:

Added sounds to the flame tower and also turned the audio manager into a prefab that works in all scenes without being a unique object. 

### March 21, 2021:

Added sounds to the laser tower. 

### March 28, 2021:

Worked on balancing the game and tried adding enemy death sounds. 

### April 4, 2021:

Did a lot of work to balance the game. See #205 for exact changes, as there is a lot. Also added a "help" button to the level UI that provides a short description of how to play the game. Lastly, Oliver and I recorded and implemented enemy death sounds. 

### April 11, 2021:

Worked on QA for the project we've been assigned.

### April 18, 2021:

Fixed laser and basic tower upgrade mixup/pierce mechanic clarity. Also modified the double pipe prefab so you can no longer shoot under it. 

### April 18, 2021:

Added a sound for when an enemy damages the player's base, added a portal that the enemies spawn from, and changed the color of the human's base. Also started working on the script for the demo vid.