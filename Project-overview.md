Testing from Milanote


Player Movement Test
The expected behaviour was that the player would move smoothly left and right while remaining within the screen boundaries. During testing, this worked correctly and the player could not move off-screen.

Player Shooting Test
The player should fire bullets upwards when the spacebar is pressed, with a cooldown to prevent spamming. This behaviour worked correctly. Bullets travelled straight upward and the cooldown system operated as intended.

Bullet Hitting Enemy Test
When a bullet collided with an enemy, the expected outcome was for the enemy to be destroyed and the score to increase by 100 points. This worked correctly; enemies were removed immediately on hit.

Enemy Movement Test
Enemies were expected to move horizontally across the screen, then drop downwards when reaching an edge. Testing confirmed this behaviour, and movement direction swapped correctly.

Enemy Shooting Test
Enemies should randomly fire bullets downward. Testing showed that enemy bullets spawned correctly and travelled toward the player.

Enemy Bullet Hitting Player Test
If the player was hit by an enemy bullet, they should lose one life and respawn in the centre. This behaviour worked correctly, and the respawn timer prevented immediate repeated damage.

Player Respawn Invulnerability Test
The player should not take damage during the respawn period. This worked as expected, and bullets during the invulnerability phase no longer caused instant additional deaths.

Bullet–Barrier Collision Test
Bullets from both the player and enemies should damage the barriers, reducing their height. Testing confirmed that barriers took damage and shrank correctly.

Wave Progression Test
When all enemies in a wave were destroyed, a new wave should spawn. This worked correctly. The next wave generated at the correct position and enemy speed increased based on wave number.

Special Enemy Behaviour Test
Tank enemies should take three hits; DoubleShot enemies should fire two bullets; RapidFire enemies should occasionally fire extra bullets. Testing confirmed that each special enemy behaved as intended.

High Score Tracking Test
The high score should update only when the player dies. This worked correctly and did not reset on restarting the game.

Title Screen Test
The game should display a title screen before starting. This worked, and pressing space progressed the game into normal play.

Game Over Screen Test
Once the player ran out of lives, a Game Over screen should appear showing the score and high score. This behaviour worked as designed.

Game Restart Function Test
Pressing space at the Game Over screen should reset the entire game state, including lives, score, wave count, enemies, and barriers. Testing confirmed that the game restarted cleanly.