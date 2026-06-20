# Asteroids

A Python/Pygame implementation of Asteroids, built by following Boot.dev's guided project course.

Object-oriented structure: a shared `CircleShape` base class handles position, velocity, and collision detection, with `Player`, `Asteroid`, and `Shot` inheriting from it. Sprite groups manage updating and drawing each frame, asteroids spawn from screen edges on a timer and split into smaller pieces on hit.

## Run it

```bash
pip install -r requirements.txt
python main.py
```

Controls: W/S to move forward/back, A/D to rotate, Space to shoot.
