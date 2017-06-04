We have started our adventure by fooling around with the creation of characters, using _finite state machines_. While it's good fun to see those characters _live_ it's now time to consider what is required in order to build our text adventure game.

I will try here to define the basic features we need. We need to start small and add new features rather than drown under too many details.

## Core feature
Our hero needs to be able to move around. There has to be some concepts of **location**. For each location there should be a **description** to explain to the player what his environment is. There is also a need for a way to allow him to travel to another location from where he is.

This could already be our first goal. There is no end of game condition yet. Our hero would wander endlessly in a few locations.

## Game structure

### Main loop
As in most games, we will need some sort of infinite loop consisting of three steps:

1. Read and process the player inputs
2. Update the world
3. Render the game

Player inputs are retrieved through the `input` function which is blocking. So we need to be careful with the order in which we executes these three steps. At the beginning of the game, it's obvious we need to decide on a starting location, display some information to the player like the location description and where he can go from here and then wait for his input.

We could temporarily create a command which would exit the game. This would prove useful during the development.

### Objects relationship
What objects would we need? It seems we need a `Location` object. What are its responsibilities?

- Hold a description of itself
- Hold a sequence of other `Location` the player can visit from here

Then we need a `Player` object. What are its responsibilities? 

- At the moment it only needs to know where it is located. 
- It needs to be able to move to another location provided it can get there from where it stands.

## Unit tests

Our code should be tested. I would suggest we use pytest for that. Tests would be located in a separate folder named `test`.

It's sometimes tricky to test parts of the code where you need to simulate player inputs or to check for the proper output on the screen. This is where patching is a nice way to go. I will elaborate later on how we can do that.