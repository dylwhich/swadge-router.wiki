# General

All messages will use the WAMP realm `swadges`

## Server-published Topics

These are topics that games can subscribe to.

### badge.<id>.button_press
```
{
    "badge_id": 12345678,
    "button": "a"
}
```

### badge.<id>.button_release
```
{
    "badge_id": 12345678,
    "button": "<a|b|start|select|up|down|left|right>"
}
```

### badge.<id>.location
```
{
    "badge_id": 12345678,
    "location": "<location-name>",
    "source": "<ir|find|station>"
}
```

### badge.<id>.low_battery
```
{
    "badge_id": 12345678,
    "voltage": 255
```

### badge.<id>.scan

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

### location.<name>.occupants

Indicates the number of badges currently considered to be at the named location.

```
{
    "location": "<name>",
    "count": 42
}

## Public Topics

These are topics to which games may publish, and will be handled by the server.

### badge.<id>.lights_simple

Sets each light on the badge to a single, static color. Each color should be an html-style numeric color value, i.e. 8 bits per color, 0xrrggbb format.

```
[<rgb>, <rgb>, <rgb>, <rgb>]
```