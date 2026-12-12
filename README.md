# spinning-cubes

3D cubes with the same three face styles:   Each cube turns 90°, pauses, then turns again, forever. Every cube gets a random axis (X, Y or Z), a random direction and its own timing. Because each turn is 90°, the cubes snap back into the tiled pattern between moves.

Settings you can change at the top of the script:

EDGE sets how big the cubes are.
TURN_TIME and PAUSE_TIME set how long a turn takes and how long cubes rest between turns.
STRIPES sets how many lines are on the striped faces.
For continuous spinning with no pause, set PAUSE_TIME to 0.
For all cubes to move at the same moment, set offset to 0 and speed to 1 inside build().
