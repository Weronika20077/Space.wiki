
## My Role

My main responsibility in the Space Invaders project was designing and developing the bunkers (protective barriers). These bunkers are positioned between the player and the enemies to protect the player from incoming enemy bullets.

## Development

I created a `Bunker` class using Python and Pygame. Each bunker was made up of smaller rectangular blocks rather than one large object.

I used `pygame.Rect()` to create the blocks and stored them in a list so that individual blocks could be removed when hit by bullets.

I developed two main methods:

- **draw():** Displays all the remaining bunker blocks on the screen.
- **collision():** Detects when bullets hit bunker blocks and removes only the affected block.

## Design Improvements

My original bunker design was quite basic, so I redesigned the arrangement of the blocks to make the bunkers look more realistic and closer to the original Space Invaders game.

I maintained the destructible block system while improving the overall appearance.

## Testing

I created basic Player and Enemy classes to test the bunker collision system. This allowed me to check that both player and enemy bullets could damage the bunkers.

I tested that individual blocks disappeared after collisions while the remaining blocks stayed visible.

## Skills Developed

Through this work, I improved my understanding of Python classes, lists, loops, Pygame rectangles and collision detection.

## Further Documentation

For a more detailed explanation of my development process, testing, challenges and improvements, please see my project documentation.

