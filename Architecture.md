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
### GameManager
### TurretBluePrint
### Shop
### Turret
### Bullet
### Enemy
### Waypoint
### WaveSpawner
### BuildManager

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
