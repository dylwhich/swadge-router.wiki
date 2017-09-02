# General

All messages will use the WAMP realm `swadges`

## Server-published Topics

These are topics that games can subscribe to.

### `badge.<id>.button.press(button, badge_id=...)`

### `badge.<id>.button.release(button, badge_id=...)`

### `badge.<id>.location(name, source, badge_id=...)`
* *location*: The name of the badge's current location
* *source*: The source used to determine the location. values are `ir`, `find`, and `station` for infrared (vive) tracking, FIND WiFi signal strength tracking, and connected access point, respectively.

### `badge.<id>.low_battery(voltage, badge_id=...)`
Could be triggered when the badge's battery is low. Voltage could be approximated

### `badge.<id>.scan(timestamp, stations, badge_id=...`

_**Note**: You should use `badge.<id>.location` instead of subscribing to this topic directly_. This topic is mainly for internal use and might not be exposed to external games.

`stations` format:
```
[
    {
        "bssid": "0a:b1:2c:d3:4e",
        "rssi": -93,
        "channel": 11
    }, {
        "bssid": "5f:06:71:28:93",
        "rssi": -108,
        "channel": 3
    }
]
```

### `badges.new(badge_id)`

Indicates that a previously unknown badge has been found. To get a list of all badges, see the RPC procedure `badges.list()`.

### `location.<name>.occupants(count, location=...)`

Indicates the number of badges currently considered to be at the named location.

### `game.<name>.player.join(badge_id=...)`

Sent to games to indicate that the specified player has joined the game. The game should then register for this badge's button press events if needed.

### `game.<name>.player.leave(badge_id=...)`

Sent to games to indicate that the specified player is no longer joined to the game. The game must un-register for any of this badge's events and stop sending updates to it. It _may_ reset the lights to a static 'off' state before doing so.

### `game.request_register()`

Sent to games to indicate that they should call `game.register()`. Probably means the server restarted or something.

## Public Publishable Topics

These are topics to which games may publish, and will be handled by the server.

### `game.kick(game_id=..., badge_id=...)`

Published from a game to indicate that the specified badge should be removed from the game, if it is currently joined to it. This will be followed by a `game.<game_id>.player.kick()` publish from the server.

### `badge.<id>.lights_static(rgb_1, rgb_2, rgb_3, rgb_4)`

Sets each light on the badge to a single, static color. Each color should be an html-style numeric color value, i.e. 8 bits per color, 0xrrggbb format.

### `badge.<id>.lights(mode, **kwargs)`
_**Note**: This part is not finalized!_ This hasn't been added to the firmware yet, so it may change and is open to comments and suggestions.

Mode may be: `static`, `blink`, `fade`, `rssi`, `rainbow`, or `return`. Each of these modes has their own options and is described in more detail below.

#### `static` mode

To set all lights simultaneously:
```
badge.<id>.lights("static", color=0x00ffff, duration=<0..4095>)
```

If duration is omitted, the lights will remain in that state until reset.

To set individual lights differently:
```
badge.<id>.lights("static", lights=[
    {"color": 0xff00ff},
    {"duration": 150, "color": 0x00ff00},
    {"duration": 1500, "color" 0xffffff},
    null
])
```

If an individual light is set to `null`, it will be unaffected by this update.

#### `blink` mode

To set all lights simultaneously:

```
badge.<id>.lights("blink", color_a=0xff0000, color_b=0x00ff00, speed=<0..15>, cycles=<0..255>);
```

To set individual lights differently:
```
badge.<id>.lights("static", lights=[
    {
        "color_a": 0xff00ff,
        "color_b": 0x00ff00,
        "cycles": 120,
        "speed": 5
    }, {
        "color_a": 0x00ff00,
        "color_b": 0x0000ff,
        "cycles": 240,
        "speed": 10
    },
    null, {
        "color_a": 0xff0000,
        "color_b": 0x000000,
        "cycles": 24,
        "speed": 1
    }
])
```

If an individual light is set to `null`, it will be unaffected by this update.

#### `fade` mode

Fade has the exact same syntax as blink.

#### `rssi` mode

To set all lights:

```
badge.<id>.lights("rssi", duration=<0..65535>, update=true, min=<-128..127>, max=<-128..127>, intensity=<0..255>)
```

To set individual lights differently:

```
badge.<id>.lights("rssi", lights=[
    {
        "duration": <int(0..65535)>,
        "update": true,
        "min": <int(-128..127)>,
        "max": <int(-128..127)>,
        "intensity": <int(0..255)>
    }, {
        "duration": 1024,
        "update": false,
        "min": -128,
        "max": 0,
        "intensity": 255,
    },
    null,
    null
]
}
```

### `badge.<id>.text(x, y, text, style=...)`

_**Note**: This is only available for supporters or upgraded badges._ This should be used for supplemental info, but shouldn't be necessary for the normal function of your game.

If style is set to 1, large text will be used. If style is set to 0, small text will be used.

The exact behavior of this and other screen-related functions is not yet fully defined; please ask if you have any questions or ideas. There may possibly be restrictions on the length of `text`, and `style` will likely have some option for scrolling at the least, and possibly others.

### `badge.<id>.request_scan()`
_**Note**: This is for internal use._

Requests that the badge begin a WiFi scan and post its results to the server.

## RPC Calls

### `badge.<id>.find_closest(count=1, percentile=0)`

Attempts to find the badge's closest neighbors. If `count` is nonzero, it will return a list of up to `count` badge IDs, sorted by those approximately closest to the badge. If `percentile` is nonzero, it will return the top `percentile` of closest badges. If both are nonzero, the top `percentile` up to `count` will be returned. The call will return immediately upon finding `count` badges, or after `0.5` seconds.

For example, `badge.123.find_closest(count=10)` could return a list of any length from 0 to 10. `badge.123.find_closest(count=100)` would likely return a much smaller list after timing out.

### `game.register(game_id, sequence=..., location=...)`

A game should call this function if it requires exclusive control over badges that have either entered an area or entered the given key sequence. At least one of `sequence` and `location` should be provided; if both are specified, either one is sufficient to cause a join.

If `sequence` is set, it should be a string of button presses to watch for (**u**p, **d**own, **l**eft, **r**ight, **b**, **a**, **s**tart, or s**e**lect). If `location` is set, 

Examples:

All badges in the location `panels1` will automatically join the game:
```
game.register("my_game", location="panels1")
```

Any badge that enters the key sequence Up, Up, Down, Down, Left, Right, Left, Right, B, A, Select, and Start will join the game:
```
game.register("my_game", sequence="uuddlrlrbaes")
```

Any badge that either enters the key sequence Up, Left, Down, Right or is in the `concerts` location will automatically join the game:
```
game.register("my_game", sequence="uldr", location="concerts")
```

### `badges.list()`

Returns a list of all known badge IDs:

```
[
    176062085577944,
    125834763270125,
    787630307432507,
    127852307437308,
    134875308918703,
    ...,
    758475307158427
]
```
