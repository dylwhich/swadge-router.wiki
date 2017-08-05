Welcome to the swadge-router wiki!

# Quick Start

The swadge game API uses the WAMP protocol for message passing and RPC. See [their documentation](http://crossbar.io/docs/Getting-Started/) for information on WAMP and its implementation library,
[autobahn](http://crossbar.io/autobahn/). Autobahn is implemented in many languages, including Python, C, C++, Java, and Javascript, and you can use any language to create a swadge game.

It is recommended that you use an example project (see below) to get started. Currently there is only a Python one, but at least Javascript and Java examples will also be made. For development, you can use the [Swadge Emulator](http://api.swadge.com:1337/) to help test your game.

## Game Overview and Lifecycle

A basic swadge game must do a few things to work properly. First, it must register to the server with a unique name upon startup and when requested by the server. At this time, it can set either a unique button sequence swadges can enter to join the game, or specify a location for automatic joining, or both. These settings can be updated at any time.

Once the game has registered, it will thereafter receive an event any time a swadge either inputs the correct sequence or moves into the designated location. It then has (almost) exclusive control over that swadge until it releases that control (or the server will indicate that the swadge became unavailable). The game can register a handler receive that swadge's button or location events, and update the swadge's LEDs and (if connected) screen. The game can also query for the nickname associated with the swadge, if it has been set.

Games can also publish statistics and achievements. There are global statistics that are tracked as combined totals for all games (e.g. score, wins, losses, time played), as well as game-specific statistics. Achievements will need to have a name and description set up before the event, and games will be able to award these to a player at any time. If you have any ideas for cool statistics or achievements, please share them in slack! They can be based on pretty much anything we can track: button presses / releases, locations, LED colors, most-played game...

# Documentation

* [WAMP Protocol](WAMP-Protocol)
* [Wire Protocol](Wire-Protocol)

# Example Projects

* [Python](https://github.com/magfest/swadge-game-python)
* [Javascript](https://github.com/magfest/panels-swadge-poller) (not pretty and in progress)
