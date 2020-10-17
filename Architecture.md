# Models:

Open image and zoom in to see fine details.

![](https://user-images.githubusercontent.com/36121183/96352526-d1bc1a00-1091-11eb-94a6-45fa2a26dc67.png)

### MoneyUI
Handles displaying the player’s money on screen by pulling the value from PlayerStats.
### LivesUI
Handles displaying the player’s lives on screen by pulling the value from PlayerStats.
### PlayerStats
Holds the amount of money the player has and the amount of lives they have. Holds initialization amounts for both as well.
### Node
Provides a place to place turrets on the map. When you try to buy a turret it will change the color of nodes when you hover them based on if you can place a turret there or not. When you click on a node it will build a turret if it is able to. 
### GameOver
Handles what happens when the GameManager decides the game is over. Pulls the amount of rounds survived from PlayerStats and displays it on screen. Also creates two buttons, one for retrying the level, one for returning to the menu.
### GameManager
Maintains the state of the game as either running or ended via the gameEnded boolean. Lets the game run as long as gameEnded is false and then calls GameOver once it becomes true (normally through a player’s lives = 0). This also controls the music of the game and what sound is played when the game is won or lost.
### TurretBluePrint
Holds a price and the prefab for a turret. Also holds the upgrades for the prefabs and the cost of these in separate int’s.
### Shop
Controls the menu where players purchase turrets from. Has buttons for each type of turret and calls the buildManager to handle building when the player decides to buy.
### Turret
The base turret class that handles setting the base stats for each turret, targeting, and shooting. There are seven different types of turret objects that then modify these stats for their needs. Stats include, range, bullet type, fire rate, damage/damage over time, slow applied to targets, VFX, rotation speed, and sounds.
### Bullet
It is the projectile that the turrets use to attack the enemies. They can have different movespeeds, effects, sounds, damage values, and secondary damages based on its values. The bullet can damage an enemy when it hits it and from a secondary effect after the bullet hits. Bullets can update based on the position of their targets and hit when they are in the enemy’s box collider.
### Enemy
Contains the six different types of enemies: Grubs, Mama, Scorps, Beetles, Drones and Carriers. These enemies move through the stage based on the waypoints that are tracked and have various stats like speed health and a boolean that tracks if it is alive. The wave spawner is connected and places the enemies on the map. The enemy moves throughout the stage taking damage from turrets and damages the player when reaching the end of the map. They also all have a death sound. 
### Waypoint
The waypoint is a set of coordinates on the map that are tracked by the enemy and controls the movement of the enemy through the map and guides the enemies to the end of the map causing the enemy to die.
### WaveSpawner
The wavespawner is in charge of placing the enemy in a specific coordinate called spawnPoint and spawns an increasingly larger number of enemies based on the waveIndex which is related to the round number from PlayerStats. The “waves” attribute is controlled by a Map that contains the enemy and amount that are spawned offset by a small position change that allows the enemies to come out spaced apart.  The waveCountDownText controls the amount of time before the next wave starts. The SpawnWave() function has a coroutine that increases the rounds and calls SpawnEnemy with the offset that was mentioned earlier.
### BuildManager
The script that controls how things are built. Houses GameObject prefab corresponding to each turret. When the player tries to build a turret this is where it is checked if they have enough money, where it subtracts from their money, and where the process of placing the turret happens. UpgradeTurret starts the process of upgrading the turret and is connected to the upgrade process in TurretBlueprint Also controls the sound that is played when the player places a turret.
# Views:

### Welcome

Within the red bounding box is the play and quit button. Players are met by this screen when they load the game. Clicking the play button will take them to the level select screen while clicking the quit button will exit the game. 

![](https://user-images.githubusercontent.com/36121183/96352496-9588b980-1091-11eb-9305-14accb37010d.png)



### Level Select

Within the red bounding box is the levels to be selected for play. The Level select screen displays the levels that are available or locked to the player. Within the green corner bounding boxes is the home button (top left), the settings/cog/gear button (bottom left), and the trophy/achievement button (bottom right). The house button returns the player to the Welcome screen. The cog/gear button will load the settings screen. The trophy button will load the achievements screen.

![](https://user-images.githubusercontent.com/36121183/96352417-f82d8580-1090-11eb-9b23-70cd8013ce72.png)

### Play Screen

Within the red bounding box at the bottom of the screen is the turret selection and play button, as well as a settings button. The Play button starts the round, it changes to a fast forward button when the round starts and then reverts back to the Play button at the end of a round. The Settings button is the pause/settings menu in game(Player can also hit esc key to bring up the pause/settings menu). The ribbon across the bottom of the screen will allow the player to select towers. The towers are all clickable(green if available, red if not available), if the player has enough money to buy them the player can place them on the map in an available location(shown as the highlighted blue box in the center of the play area). The images of towers will be an image of the specific tower but it will not have a background once we set it up in the game. Within the green bounding box at the top of the screen is the player stats view. Here is where the number of lives, the amount of money, and the round number is displayed to the player. Within the blue boudning box is the tower management screen, from here players can upgrade and sell the turret. 

![](https://user-images.githubusercontent.com/36121183/96352435-1b583500-1091-11eb-8411-0e2d92af602c.png)

### Pause Menu

Within the red bounding box contains the pause menu  view for the game, the overall game sound, game music, and a button to erase the save would be located within this view, as well as the ability to go to the home menu.

![](https://user-images.githubusercontent.com/36121183/96352434-18f5db00-1091-11eb-90f3-232f0196a63f.png)

### Achievement Menu

Within the red bounding box contains the achievements view, when hovered over it will show the requirements for said achievement. If the achievement has not been achieved then the box will be greyed out.

![](https://user-images.githubusercontent.com/36121183/96352439-2743f700-1091-11eb-8dd6-820ebde44abe.png)

### Settings Menu

Within the red bounding box contains the settings for the game, the overall game sound, game music, and a button to erase the save would be located within this view.

![](https://user-images.githubusercontent.com/36121183/96352473-61ad9400-1091-11eb-8e9d-03f3e2a44b61.png)

### Dialogue Screen

Within the red bounding box is the dialogue view. Dialogue would happen at the beginning and/or end of a level, most UI elements will be removed. An image representing the speaker will be displayed on the bottom left corner of the screen. A dialogue box with their name and what they are saying will be displayed across the bottom of the screen next to their image. 

![](https://user-images.githubusercontent.com/36121183/96352481-6b36fc00-1091-11eb-8e3f-8165e8ef37fd.png)
