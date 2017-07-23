# General

All messages will use the WAMP realm `swadges`

## Server-published Topics

These are topics that games can subscribe to.

### `badge.<id>.button.press`
```
{
    "badge_id": 12345678,
    "button": "a"
}
```

### `badge.<id>.button.release`
```
{
    "badge_id": 12345678,
    "button": "<a|b|start|select|up|down|left|right>"
}
```

### `badge.<id>.location`
```
{
    "badge_id": 12345678,
    "location": "<location-name>",
    "source": "<ir|find|station>"
}
```

### `badge.<id>.low_battery`
```
{
    "badge_id": 12345678,
    "voltage": 255
```

### `badge.<id>.scan`

_*Note*: You should use `badge.<id>.location` instead of subscribing to this topic directly_. This topic is mainly for internal might not be exposed to external games.

```
{
    "badge_id": 12345678,
    "timestamp": 1500000000,
    "stations": [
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

### `location.<name>.occupants`

Indicates the number of badges currently considered to be at the named location.

```
{
    "location": "<name>",
    "count": 42
}
```

## Public Publishable Topics

These are topics to which games may publish, and will be handled by the server.

### `badge.<id>.lights_simple`

Sets each light on the badge to a single, static color. Each color should be an html-style numeric color value, i.e. 8 bits per color, 0xrrggbb format.

```
[<rgb>, <rgb>, <rgb>, <rgb>]
```

### `badge.<id>.lights`
_*Note*: This part is not finalized!_ This hasn't been added to the firmware yet, so it may change and is open to comments and suggestions.

```
{
    "mode": "<static|blink|fade|rssi|rainbow|return>",
    ...
}
```

#### `static` mode

To set all lights simultaneously:
```
{
    "mode": "static",
    "duration": <null|int(0..4095)>,
    "color": 0x00ffff
}
```

If duration is omitted, the lights will remain in that state until reset.

To set individual lights differently:
```
{
    "mode": "static",
    "lights": [
        {
            "color": 0xff00ff
        }, {
            "duration": 1500,
            "color": 0x00ff00,
        }, {
            "duration": 1500,
            "color": 0xffffff,
        },
        null
    ]
}
```

If an individual light is set to `null`, it will be unaffected by this update.

#### `blink` mode

To set all lights simultaneously:

```
{
    "cycles": <int(0..255)>,
    "speed": <int(0..15)>,
    "color_a": 0xff0000,
    "color_b": 0x00ff00
}
```

To set individual lights differently:
```
{
    "mode": "blink",
    "lights": [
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
        },
        null
    ]
}
```

If an individual light is set to `null`, it will be unaffected by this update.

#### `fade` mode

Fade has the exact same syntax as blink.

#### `rssi` mode

To set all lights:

```
{
    "mode": "rssi",
    "duration": <int(0..65535)>,
    "update": true,
    "min": <int(-128..127)>,
    "max": <int(-128..127)>,
    "intensity": <int(0..255)>
}
```

To set individual lights differently:

```
{
    "mode": "rssi",
    "lights": [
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

## RPC Calls

### `game.<id>.join_mode()`

Must be implemented by any game that would like exclusive control over badges that join it. The game should return a json object with at least one of `sequence` and `location`. If `sequence` is set, it should be a string of button presses to watch for (*u*p, *d*own, *l*eft, *r*ight, *b*, *a*, *s*tart, or s*e*lect)

Examples:

All badges in the location `panels1` will automatically join the game:
```
{ "location": "panels1" }
```

Any badge that enters the key sequence Up, Up, Down, Down, Left, Right, Left, Right, B, A, Select, and Start will join the game:
```
{ "sequence": "uuddlrlrbaes" }
```

Any badge that either enters the key sequence Up, Left, Down, Right or is in the `concerts` location will automatically join the game:
```
{
    "sequence": "uldr",
    "location": "concerts"
}
```

