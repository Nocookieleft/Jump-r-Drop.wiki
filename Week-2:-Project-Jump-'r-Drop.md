Jump 'r Drop
=============

####Finished:

- jump animation of the avatar
- avatar moving repeatedly horizontally within the screens bounds
- avatar turning around when hitting edge of the screen left or right
- avatar not rotating when in contact with another sprite



####Working on:

- platforms generating: they are now generating on a time interval--> might want to change that.
- platforms populating the screen at start: currently only populating half the screen, although the ground floor does render nicely
- physicsBody: implementing the relations of the platforms with the avatar, currently they are bumping into each other, but we want the avatar to be able to recognise the platforms position as the new baseline. The avatar needs to be able to jump when on another platform than the ground floor (not yet possible).
- Restart function and Game Over scene: does not load correctly


###To do:

- Highscores: keep track of scores / save them / present them at end of game
- Game Over Screen: ask for name and present scores
- Overall relations: platforms / gravity / avatar etc
