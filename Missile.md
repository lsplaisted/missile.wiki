# Overview

The missile is the player who tries to hit the satellite.

![](https://github.com/user-attachments/assets/88773e8a-6c01-43ec-b075-84f7dcdb47a4)

# Winning and Losing

The missile can win in two different ways.
- Hitting the satellite.
- The satellite hitting an asteroid.

The missile can also lose in two different ways.
- Running out of time.
- Getting hit by an asteroid.

# Bot

The bot for the missile is pretty easy to avoid.

The bot points towards the satellite and accelerates if it is within 45 degrees of pointing towards the satellite. The Bot has an ability (thanks to lazy coding) of being able to immediately stop its rotation. It has a very basic asteroid avoidance system.