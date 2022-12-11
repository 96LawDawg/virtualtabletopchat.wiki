## Getting Started

To play a game, in a modern browser or newish mobile device, go to [https://virtualtabletop.io](https://virtualtabletop.io). This will create a new "room" with a random 4-digit alphanumeric code as the URL. You can also work in a room with a custom name that you choose yourself. To do this, just type in the first part of the URL (https://virtualtabletop.io/).  After that, just enter whatever text you want to use as the URL for your room. For example, https://virtualtabletop.io/Icons.  URL names are case sensitive.  If the room already exists, you will be taken to that existing room. If you have an existing room, you can invite others to join the room simply by giving them the complete URL (e.g. https://virtualtabletop.io/Icons).

## Game Shelf

### Basics

When you first enter a room, you will see the Game Shelf for that room.  The Game Shelf area will be blank but all the games available in the Public Library will be shown.

To play a game, click on the name of the game. A new sidebar will open with a blue and white play button for each variant in that game. Click on the play button and the game begins. You and all other players are moved out of the Game Shelf and into the Active Game mode. Any players that join the room once an active game is in progress will see that active game. If an active game is not in progress, other players joining the room will see the Game Shelf. Players can independently pull up and navigate the Game Shelf, even while an Active Game is in progress, without changing the view for the other players in that room.

### Switching Games

To choose another game to play, click on the Game Shelf. Choose another game and press the play button. You will be prompted to confirm your choice. If you "Load New Game," all unsaved changes (see below for saving instructions) will be lost. Clicking "Resume Current Game" (or the X close button) will take you back to the Active Game without making any changes.

### Stars

You can add a game to your room's Game Shelf by clicking on the white star icon in the Public Library list. This will make the game easier to find in your room as it will by in your personal, curated list of games you have starred. The starred game will be moved from the Public Library to the Game Shelf. You can remove the game from your shelf and return it to the library by clicking on the yellow star icon. This will not modify or remove any saved games.

After clicking on a game, when you view its information in the sidebar, the number of times the game as been starred across all VTT rooms is indicated by the number below the star.

### Saving Active Game

At the top of the shelf is a "Save Active Game" button. A pop-up menu asks you to confirm your decision and gives you an option to include game notes. The field defaults to include the names of the current active players. The current date is automatically added.  Once you save your first game, a new category of items, In-Progress Games, is added to your game shelf. Once saved, you cannot modify the game, but you can add as many saved versions as you want. To remove a saved game, click on it and in the side bar, select the hamburger (3 lines) icon. Press Delete and then confirm your decision on the pop-up.

### Game Metadata

After clicking on a game, information about it is displayed in a sidebar. The top section shows the name of the game, the library image, the number of stars (yellow indicating that it is in your Game Shelf), how long it takes to play, one of the various modes of play, and a general description of the game in a few sentences.

The next section contains information about the variants. Each variant can have its own image and description. Also displayed are the languages for that variant as well as the number of players supported. If no language information is displayed, then it is a "universal" game in the sense that it should mostly be playable to anyone, even those who cannot read or understand English.

The third section may include a different image (of the game that the Public Library game is similar to). It will also contain the name of the "similar to" game, its year of publication, and when available, a link to the game's page on the boardgamegeek.com website. Other information in that section may include awards the "similar to" games has won and a link to rules for how to play the game.

The last section may include rules for how to play the game and instructions on how to actually make the game work on VTT. Finally, there will be an attribution section listing who made the game and the source files for any artwork or other potentially copyright protected source material.


Alternatively, if you have an existing .vtt or .pcio file, you can upload it from the same screen using the blue "Upload files" button. For .pcio files, some of its newest features may not be incorporated into VirtualTabletop.io yet. Compatibility is something we are always working on.

While everything you need to run your own games or one of the public library games (see [[Games]]) is provided by the VirtualTabletop.io website, you should know that the code is open source and available for more advanced users to download, tweak, and run their own game servers if they want.  More information about that is available in [[Internals]].

### Filters

At the top of the Game Shelf are various filters to limit the display to certain items. Typing into the search bar will filter results based on the searched terms. Drop down menus can filter on things such as the type of VTT file, number of players, time it takes to play, languages, and game mode. The results displayed can be sorted in a number of ways, such as by name, year, or stars. By default, the type of file (dice icon) is set to Games. Other types include Tutorials and Assets. Tutorials are for game designers who want to understand how to use VTT capabilities. Assets are for game designers and include a few graphics resources. Also by default, the sort order is "by Name" of the game as it appears in VTT. The language filter includes the option to also search for "None." So for example, a filter for "de-DE" will show games that are in German whereas a filter for "de-DE + None" will show games in German and universal games with no language requirement.

## Active Game

When playing a game, VTT highlights the "Active Game" (and/or play arrow) button. This is the mode used to play games. The game room is always 1600 x 1000 (or some ratio of that). The blue and white sidebar adjusts depending on the size of the screen. You can leave the active game by pressing on any button on the sidebar or even closing the browser. When you return to the room, the game will be in the same state it was before (unless another player changed it).

## The Player list

The third icon on the sidebard displays the Player List. This list shows all unique player IDs of everyone that has been in the room. Your personal player name is at the top in the area labeled "Me."  Currently active, in the room, players are in bold, bright text in the area labeled "Other Players."  The non-bold player names have been in the room, but are not currently in it. A player can customize their name by clicking on the text by their default assigned name ("Guest" followed by 3 random numbers). Players can also change their color by clicking on the color icon by their name and then choosing a color in the pop-up screen that follows.  This color is displayed to everyone else in the room when the user moves the mouse or clicks/touches the screen.

Some games display player names in the position they have chosen to "sit" in by clicking on a seat widget or other object in the game room. Having customized player names will help identify the players to one another. In other games, players type their name in to a designated space on the screen. In that case, the player name from this player list screen will not be used.

### About

The fourth button provides some basic information about virtualtabletop.io.

### Edit mode

The last large button, opens Edit mode. This is described further in [[Editing-JSON]].

### Other Buttons

At the other end of the sidebar are a group of smaller buttons.  The Add Widget button allows you to add a new type of object into the room. This is discussed further in [[Creating-Games]]. The Sound button controls the volume of any sounds generated by a VTT game. Very few games use sound. The Lights button is used to enter or leave dark mode. And the Fullscreen button does exactly what it implies.

You can use the Escape key to exit the screens or pop-ups created by pressing on most of the menu buttons. Pressing the Escape key is generally the same as pressing the Active Game button.





## Managing games

### Saving games

There are several ways to save a game. The first one is when you enter a blank new room for the first time.  Look for the save room button towards the top left of the screen.  That button (and the rest of that overlay) are available until you save the room or add a room from another source (upload, public library, etc.).

The other three ways begin by clicking on the chess pieces game list icon. You can create a new game within the same room by clicking on the large plus sign at the end of the graphical table. Then click on the blue "Save room state" button. This will open the Edit game menu. The only thing you must do is, at the bottom, click on the blue "Save" icon. You can also, optionally, give the game a name, enter information about the game in the large white space for the variant. If you start making a game from an empty room, this is how you will need to save the game, but first you must add a game to the room. So add any game from the public library to your room.  Then click on the big plus sign in the square next to the game you just added.  From there, click on save room state and you will be able to save what you started. Be sure to click the save icon when done.

Alternatively, having clicked the game list icon, you can mouse over the current game and click on the blue "Edit" button. This takes you to the same Edit game screen as before. However, instead of using the save button, you will want to find the text right above that saying "Add variant." From there, click on the "Use current room state" blue button. This will add a variant into the same room. From there you can enter information about the variant into the text boxes. When done, click on the blue "Save" button.

Finally, and be careful with this one, you can mouse over the current game and click on the blue "Edit" button to go back to the same Edit game screen. From there, look for the text "Attribution" and then click on the "Update variant using current room state" blue button. As soon as you do that, the default saved/starting state of the game will be overwritten with the current room state. This cannot be reversed except by uploading a new version of the room from the public library or .vtt file.

### Managing games and variants

See some of the previous topics above about how to add or save games for more information about this. To remove games completely, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. Then scroll to the bottom and look for the blue "Remove" button.  This will immediately remove the game completely from your library without further prompt. It is permanently gone at that point and can only be retrieved by adding it back from the public library or a .vtt file.

If you just want to remove a variant, in the Edit game menu, look for the blue "Remove variant" button that is just below the large block of white space for the variant you want to remove. Click that button and the variant will be permanently and instantly removed.

### Saving an offline copy

There are two ways to do this.  If you just want to save a single game or variant, go to the Edit games menu by clicking on the chess pieces game list icon and then the "Edit" button for the game you want. To save all variants, scroll to the bottom and click the blue "Download" button. To save just one variant, click the blue "Download variant" button below the large block of white space for the variant you want to save.

If you want to save everything in your room exactly as it is, click on the chess pieces game list icon and then find the large plus sign in the graphical table. Mouse over it then click on the blue "Download all" button. This will create a .vttc file that has all the games in the room.  This is not a common way to save or use VTT.  Most games are saved as individual .vtt files.

## Troubleshooting

Have you tried turning it off and on? Seriously, sometimes just refreshing the browser will fix a few simple problems. If that doesn't work, you can ask for assistance in the #help channel of our Discord server. If you have not yet joined the server, see the link in [[Guidelines for Use and Privacy Policy]].

## Privacy and security
All rooms in VTT are public. Anyone can enter any room and do anything in that room that you can do. The fact that the room identifier may be known only to you will provide some protection against unwanted intrustion. However, this warning applies equally to people you have invited into your room. It is extremely easy to alter a room, or to cheat, in VTT, and there is no way to prevent it programmatically.

