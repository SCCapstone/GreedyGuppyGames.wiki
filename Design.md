# Design
1. [Tower Design](#Tower-Design)  
1.1 [Basic Tower Design](#Basic-Tower-Design)  
1.2 [Cannon Tower Design](#Cannon-Tower-Design)  
1.3 [Electric Tower Design](#Electric-Tower-Design)  
1.4 [Flame Thrower Tower Design](#Flame-Thrower-Tower-Design)  
1.5 [Laser Tower Design](#Laser-Tower-Design)  
1.6 [Machine Gun Tower Design](#Machine-Gun-Tower-Design)  
1.7 [Support Tower Design](#Support-Tower-Design)  
2. [Enemy Design](#Enemy-Design)  
2.1 [Grubs and Mamas](#Grubs-and-Mamas)  
2.2 [Scorps](#Scorps)  
2.3 [Beetles](#Beetles)  
2.4 [Drones](#Drones)  
2.5 [Carriers](#Carriers)  
2.6 [Wave Design](#Wave-Design)  
3. [Scenery](#Props-and-Scenery)  
3.1 [Props](#Props)  
3.2 [Walls and Play Tiles](#Walls-and-Play-Tiles)  
3.3 [Skyboxes](#Skyboxes)
4. [Wireframe](#Wireframe)  
4.1 [Welcome Screen](#Welcome-Screen)  
4.2 [Level Select](#Level-Select)  
4.3 [Level 1](#Level-1)  
4.4 [Play Area](#Play-Area)  
4.5 [Play Area tower selected on left](#Play-Area-tower-selected-on-left)  
4.6 [Play Area tower selected on right](#Play-Area-tower-selected-on-right)  
4.7 [Pause Screen](#Pause-Screen)  
4.8 [Scene Example](#Scene-Example)  
4.9 [Achievements](#Achievements)  
4.10 [Settings](#Settings)
5. [Color Scheme](#Color-Scheme)  
5.1 [Human](#Human)  
5.2 [Alien](#Alien)  
5.3 [Menu](#Menu)  




## Tower Design
Below are the seven tower types we are planning on implementing with images and descriptions of upgrades included. The tower models came from [u/QuaterniusDev](https://www.reddit.com/user/QuaterniusDev/) on Reddit and his website can be found [here](http://quaternius.com/). The original files for the towers can be found [here](https://drive.google.com/drive/folders/1HenXNzxU2HJMDOGQj9LKRHk9eHrBgoya).

### Basic Tower Design

![Single Basic Tower](https://user-images.githubusercontent.com/69769204/94964371-b4028880-04c7-11eb-9a2a-9709ed102fc7.jpg)

![Basic Tower Designs](https://user-images.githubusercontent.com/69769204/94101621-391ddb80-fdfe-11ea-8d8a-5380655e6e89.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Gun 	|  	|
| Bullet Type 	| Single Bullet 	|  	|
| Fire Rate 	| Medium 	|  	|
| Projectile Speed 	| Medium 	|  	|
| Cost 	| Low 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Gun 3 	| Gun 2 	|
| Upgrade 1 	| More Damage 	| Faster Fire Rate 	|
| Upgrade 2 	| More Pierce 	| More Range 	|
| Upgrade 3 	| More Pierce 	| Faster Fire Rate / Projectile Speed 	|

### Cannon Tower Design
![Cannon Tower Designs](https://user-images.githubusercontent.com/69769204/94101622-391ddb80-fdfe-11ea-8edd-60fd4a4acfe4.jpg)

| Trait | Description 	|  	|
|-	|-	|-	|
| Base Model 	| Cannon 1 	|  	|
| Bullet Type 	| Rockets 	|  	|
| Fire Rate 	| Low 	|  	|
| Projectile Speed 	| Low 	|  	|
| Cost 	| Medium 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Cannon 2 	| Cannon 3 	|
| Upgrade 1 	| Bigger Bombs 	| More Range 	|
| Upgrade 2 	| More Damage 	| Faster Fire Rate / Projectile Speed 	|
| Upgrade 3 	| Frag Bomb 	| Tracking 	|

### Electric Tower Design
![Electric Tower Designs](https://user-images.githubusercontent.com/69769204/94101624-39b67200-fdfe-11ea-97bd-d583234a7344.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Teleporter 1 	|  	|
| Bullet Type 	| AOE 	|  	|
| Fire Rate 	| Medium 	|  	|
| Projectile Speed 	| Instant 	|  	|
| Cost 	| Low 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Teleporter 3 	| Teleporter 2 	|
| Upgrade 1 	| More Damage 	| Bigger Range 	|
| Upgrade 2 	| DoT Damage 	| Slow 	|
| Upgrade 3 	| Arc Damage 	| Constant Slow 	|

### Flame Thrower Tower Design
![Flame Thrower Tower Designs](https://user-images.githubusercontent.com/69769204/94101625-3a4f0880-fdfe-11ea-9c74-c8fdacef48cf.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Gear Cannon 1 	|  	|
| Bullet Type 	| Flames 	|  	|
| Fire Rate 	| Constant 	|  	|
| Projectile Speed 	| Medium 	|  	|
| Cost 	| High 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Gear Cannon 2 	| Cannon 5 	|
| Upgrade 1 	| More Flames 	| Acid Shooter 	|
| Upgrade 2 	| Fire can spread to others 	| More Damage 	|
| Upgrade 3 	| Much longer Range 	| Acid left on ground on kills 	|

### Laser Tower Design
![Laser Tower Designs](https://user-images.githubusercontent.com/69769204/94101626-3a4f0880-fdfe-11ea-913c-fdfbb2c3285a.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Laser 1 	|  	|
| Bullet Type 	| Laser 	|  	|
| Fire Rate 	| High 	|  	|
| Projectile Speed 	| High 	|  	|
| Cost 	| High 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Laser 3 	| Laser 2 	|
| Upgrade 1 	| 2 Laser 	| Bigger Laser 	|
| Upgrade 2 	| Faster Fire Rate 	| Stronger Laser 	|
| Upgrade 3 	| Constant Laser 	| Longer Laser 	|

### Machine Gun Tower Design
![Machine Gun Tower Designs](https://user-images.githubusercontent.com/69769204/94101627-3ae79f00-fdfe-11ea-997b-d2f37042ff13.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Gun 5 	|  	|
| Bullet Type 	| Single Shot 	|  	|
| Fire Rate 	| High 	|  	|
| Projectile Speed 	| Medium 	|  	|
| Cost 	| Medium 	|  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Gun 8 	| Gun 9 	|
| Upgrade 1 	| 2x Fire Rate 	| 4x Fire Rate 	|
| Upgrade 2 	| Better Aim 	| More Pierce 	|
| Upgrade 3 	| More Damage 	| Faster Fire Rate 	|

### Support Tower Design
![Support Tower Designs](https://user-images.githubusercontent.com/69769204/94101628-3ae79f00-fdfe-11ea-8316-5a2bfc71e4cf.jpg)

| Trait 	| Description 	|  	|
|-	|-	|-	|
| Base Model 	| Upwards 1 	|  	|
| Bullet Type 	| - 	|  	|
| Fire Rate 	| - 	|  	|
| Projectile Speed 	| - |  	|
| Cost 	| High |  	|
| Upgrades 	| Tier 1 	| Tier 2 	|
| Upgrade Model 	| Upwards 3 	| Upwards 2 	|
| Upgrade 1 	| Bigger Range 	| Boosts Range of Towers 	|
| Upgrade 2 	| Cheaper Towers in Range 	| Boost Missile / Attack Speed 	|
| Upgrade 3 	| Make more money 	| can hit all types of enemies 	|

### Enemy Design
Below are the designs for the enemies that we are planning on implementing. The enemies are from [Meshtint Studio](https://assetstore.unity.com/publishers/3867) and from [Autarca](https://assetstore.unity.com/publishers/34336). The links to the packs we used specifically are [here](https://assetstore.unity.com/packages/3d/characters/creatures/polygonal-alien-magantis-120098), [here](https://assetstore.unity.com/packages/3d/characters/creatures/polygonal-alien-horror-120690), [here](https://assetstore.unity.com/packages/3d/characters/creatures/meshtint-free-polygonal-metalon-151383), and [here](https://assetstore.unity.com/packages/3d/vehicles/space/alien-ships-pack-131137).

### Grubs and Mamas
![Enemy Design](https://user-images.githubusercontent.com/61849718/94310323-780b7880-ff47-11ea-8e44-1e20a3eafea7.png)
![Grub](https://user-images.githubusercontent.com/61849718/94964298-92a19c80-04c7-11eb-9764-155171b07f19.png)

Grubs are your standard early game "grunt" unit. They die fast and offer little cash when killed individually. They exist to allow players to build up early cash to then branch out in their tower configuration. Mamas on the other hand are fairly healthy and explode into a bunch of Grubs when killed. Their purpose is to give their babies a fighting chance of making it to the end.

### Scorps
![](https://user-images.githubusercontent.com/61849718/94310328-793ca580-ff47-11ea-97c9-085d43c1c5af.png)

Scorps are the veteran basic units of the alien army. Scorps are moderately fast and are protected by their rough exoskeleton. They replace Grubs as the "grunt" unit in later levels and, as such, provide a low but steady source of cash. They also have more health than Grubs so poorly though out tower configs may face issues when encountering many Scorps.

### Beetles
![](https://user-images.githubusercontent.com/61849718/94310331-7b066900-ff47-11ea-9114-60497faff167.png)

Beetles are the mechanized infantry of the alien army. They are slow-moving but can take a beating and keep moving forward. These units are similar to the Mamas in that they support their allied aliens but focus on keeping them alive as opposed to spawning new ones. Due to their beefy nature, they provide a nice chunk of cash when killed.

### Drones
![](https://user-images.githubusercontent.com/61849718/94310335-7c379600-ff47-11ea-86f7-c7ab584a1ed1.png)

Drones are the scout units for the aliens. They move lighting quick but are destroyed with minimal effort. This means that they give very little cash upon death but can take advantage of something like a Beetle drawing the heat and sprinting to the finish. These encourage players to have multiple lines of defense.

### Carriers
![](https://user-images.githubusercontent.com/61849718/94310341-7d68c300-ff47-11ea-8160-1ef5a65bc056.png)

Carriers are the primary dropship of the alien fleet. They come in low and slow and can take a beating. When they are finally brought down they surprise their enemies with a gang of Scorps. Think of these units as super Mamas who can not only take more hits before going down but also spawn beefier offspring. They provide a high amount of cash upon death and usually only show up at the end of levels.

### Wave Design

Each level will have waves of increasing difficulty. Early waves will start levels off with easy to destroy enemies that provide players with enough cash to upgrade/build towers in different configurations, these are mostly Drones and Grubs with the occasional Scorp. Medium levels will continue to provide players with cash but also act as difficulty gates that pose a legitimate challenge, this is where the Mama units start to become the primary source of Grub while Scorps replace Grubs as the most common unit. Beatles also show up here to act as tanks for the other units. Finally, the last few waves test the quality of a player's given tower configuration. At this stage, Carriers start to show up and drop Scorps when they are destroyed. This is where poorly thought out configurations fail and where intelligently designed ones can rack up points.

## Props and Scenery
These assets are used in the construction of the maps and playspaces.

### Props
Here are some props that spice up the look of the levels.
![Props](https://user-images.githubusercontent.com/27519133/94307845-82c40e80-ff43-11ea-828e-131c6a331328.png)

### Walls and Play Tiles
These walls and tiles are used to both make the levels look good and to place towers on.
![Walls and Play Tiles](https://user-images.githubusercontent.com/27519133/94307836-7d66c400-ff43-11ea-9e11-c6225073a8fa.png)

### Skyboxes
These are background images for menus and levels.

![1](https://user-images.githubusercontent.com/27519133/94308115-07169180-ff44-11ea-80b6-92aa76432a24.png)
![2](https://user-images.githubusercontent.com/27519133/94308556-b05d8780-ff44-11ea-94f8-69455fa2734f.png)
![3](https://user-images.githubusercontent.com/27519133/94308559-b0f61e00-ff44-11ea-839f-4c035fee4d0d.png)
![4](https://user-images.githubusercontent.com/27519133/94308563-b18eb480-ff44-11ea-9f38-f355abe26393.png)
![5](https://user-images.githubusercontent.com/27519133/94308566-b18eb480-ff44-11ea-8e6a-51a65518ecc0.png)
![6](https://user-images.githubusercontent.com/27519133/94308568-b2274b00-ff44-11ea-91d3-8d4e1c85e889.png)

## Wireframe  
### Welcome Screen  
Players are met by this screen when they load the game. There are 4 buttons and one link. When a player click/selects the Play button the Level Select screen will load. If the player instead selects the Quit button, the game will close. The Settings button will load the Settings screen and the Achievements button will load the Achievements screen. The link at the bottom of the Welcome screen will take the player to our Github Wiki page.  
![0](https://user-images.githubusercontent.com/69769204/94309989-e996f700-ff46-11ea-9696-506a2fa1cbbb.png)  
### Level Select  
The Level select screen displays the levels that are available or locked to the player. There is a button(right facing arrow) to move to the next page with more levels. When a player selects a level, a preview of the map will load. The House button returns the player to the Welcome screen. The cog/gear button will load the Settings screen. The Trophy button will load the achievements screen.  
![1](https://user-images.githubusercontent.com/69769204/94309976-e865ca00-ff46-11ea-8614-260b05e9bd99.png)  
### Level 1  
After selecting a level in the Level select screen you will see a preview of the map and what it looks like before loading into the play area. When a player click/selects the preview image, the Play area screen will load. There is an option to return to the Level select screen(back arrow). The cog/gear button will load the Settings screen. The Trophy button will load the achievements screen.  
![2](https://user-images.githubusercontent.com/69769204/94309975-e7cd3380-ff46-11ea-93f6-7e0ab937c770.png)  
### Play Area  
The Play button starts the round, it changes to a fast forward button when the round starts and then reverts back to the Play button at the end of a round. The Settings button is the pause/settings menu in game(Player can also hit esc key to bring up the pause/settings menu). At the top of the screen the current round will be displayed. The heart is the total life left, the dollars is the amount of money the player has. The ribbon across the bottom of the screen will allow the player to select towers. The towers are all clickable(green if available, red if not available), if the player has enough money to buy them the player can place them on the map in an available location(shown as the highlighted blue box in the center of the play area). The images of towers will be an image of the specific tower but it will not have a background once we set it up in the game.  
![3](https://user-images.githubusercontent.com/69769204/94309984-e8fe6080-ff46-11ea-8baf-f41e3fe6ffba.png)  
### Play Area tower selected on left  
When a tower is selected that has been placed on the map it brings up the upgrade menu. If an upgrade is purchasable it will show as white, if not it will be greyed out. The sell button will show how much the tower can be sold for. The player can exit this menu by either clicking the X button or clicking off the window. This menu will only display if the tower is placed or has been placed on the _**right**_ side of the play area.  
![4](https://user-images.githubusercontent.com/69769204/94309980-e8fe6080-ff46-11ea-80eb-d5488be8840c.png)  
### Play Area tower selected on right  
When a tower is selected that has been placed on the map it brings up the upgrade menu. If an upgrade is purchasable it will show as white, if not it will be greyed out. The sell button will show how much the tower can be sold for. The player can exit this menu by either clicking the X button or clicking off the window. This menu will only display if the tower is placed or has been placed on the _**left**_ side of the play area.  
![5](https://user-images.githubusercontent.com/69769204/94309982-e8fe6080-ff46-11ea-8965-87a6ad7ed193.png)  
### Pause Screen  
The game is paused with the option to go back home or restart the match, it can be unpaused by clicking the X button or pressing esc key.  
![6](https://user-images.githubusercontent.com/69769204/94309977-e865ca00-ff46-11ea-99eb-d4eaed971a9c.png)  
### Scene Example
Dialogue would happen at the beginning and/or end of a level, most UI elements will be removed. An image representing the speaker will be displayed on the bottom left corner of the screen. A dialogue box with their name and what they are saying will be displayed across the bottom of the screen next to their image.  
![7](https://user-images.githubusercontent.com/47677672/94314529-a93b7700-ff4e-11ea-8503-2f0ef32428eb.png)  
### Achievements
Achievements show requirements when hovered over. Icons would be grayed out when not achieved and will display when achieved.   
![8](https://user-images.githubusercontent.com/47677672/94313847-75ac1d00-ff4d-11ea-9ff4-0c0dad78dab7.png)  
### Settings  
Here players can control the volume of the game and music. Players can also delete their save file if they want to start the game from the beginning.   
![9](https://user-images.githubusercontent.com/47677672/94344578-63ce8680-ffee-11ea-8307-3e191c2aa24b.png)

## Color Scheme
### Human
This is the human color scheme. These are the structures that the player uses and give off an "allied" feel.

![1](https://user-images.githubusercontent.com/27519133/94320216-6da6aa00-ff5a-11ea-86e0-b32aa4852c9d.png)

### Alien
This is the alien color scheme. These are enemy units that attempt to destroy the player's base and are designed to be not only "antagonistic" feeling but also otherworldly.

![2](https://user-images.githubusercontent.com/27519133/94320219-6da6aa00-ff5a-11ea-98b3-088254bc5a15.png)

### Menu
This is the color scheme for all extraneous menus. This pallet is used to show that buttons are important or when an upgrade is available.

![3](https://user-images.githubusercontent.com/27519133/94320220-6da6aa00-ff5a-11ea-8c00-e1e6d24372fa.png)