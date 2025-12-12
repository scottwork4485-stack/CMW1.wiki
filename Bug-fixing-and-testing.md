During development, several bugs were discovered and resolved. One major issue occurred when the game attempted to select a random enemy to fire a bullet after all enemies in a wave had been destroyed. Because the list was empty, the function call random.choice(self.enemies) caused an IndexError. This was fixed by adding a simple guard condition that checks whether the enemy list contains at least one enemy before choosing a shooter.

Another significant bug involved the spawning position of new waves. After destroying all enemies, the next wave sometimes appeared too low on the screen, causing enemies to immediately detect a boundary and drop repeatedly. This problem occurred because enemy positions were not reset properly. The fix involved rebuilding the enemy grid from scratch during each wave and resetting the movement direction to ensure consistent behaviour.

The destructible barriers also initially failed to function. Although bullets visually passed over them, no collisions were detected. The cause was that barriers had no proper hitboxes. By assigning each barrier a pygame.Rect and updating its height dynamically, the collision system began working correctly and barriers took damage as intended.

Finally a minor but important issue involved the score text not appearing on the screen. Although the score value updated internally, the score was never drawn. Adding the proper blit call in the draw function resolved this.

All major issues were corrected and the game works as intended.