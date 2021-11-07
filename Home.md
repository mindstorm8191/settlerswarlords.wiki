Welcome to the Settlers & Warlords wiki!

This wiki will be divided into 3 sections: [[players]] (everything players need to know), [[dev-notes]] (notes about the code & design) and [[dev-plans]] (things we plan to add to the game). The plan is for each of these areas to evolve over time, as game development progresses.
I thought I would use this area to explain a few things about the design of everything.

1. I have had several people suggest I use a PHP framework such as Laravel or something similar.  While I would like to include that (both to benefit the game, and to provide experience for myself), my web host doesn't offer that feature. I know there are hosts out there that will do so for only be a few dollars a month, but that is still money I just don't have, to be spent on a project I (in all likelihood) won't finish.

2. You may have noticed that all the database tables start with 'sw_'. This is necessary for my implementation of this project online, as my host allows only a certain number of databases, and I'm near that limit.

3. I am not opposed to using classes in PHP to help manage things. But I don't want to use classes just for the sake of having them. They can sometimes add complexity with no real benefits. If there is a benefit to having them, in whatever context, I am open to the suggestion.

## How the map generation code works ##

The maps in this game (both world map and local maps) are generated completely by code.  Map generation is something I really struggled with when working on Vesuvius, but came up with this routine while working on DanIdle.

It works like this: a series of biome points are generated, and given a random location & biome type. This starting point is added to a list of spots for that biome. Then, loop through all the biome points repeatedly. In this loop, we will pick a random existing spot from our list, and attempt to expand this biome in any direction from this location. If it is successful, that new location is added to our spots list. If everywhere around this spot has already been given a biome, that spot is deleted from the list.  This loop continues until all the biomes have run out of spots, meaning the map has been completely filled in.

This leaves you with a kind of clustered effect. The size of the clusters can be adjusted; my code is set to have a fixed cluster density for any size of world map. Another advantage is that the map can be expanded in any direction by 'copying' biome types along shared edge(s) and adding new clusters for the new space.
