# Config usage
There are a couple of config options available. I've listed them here.

| Config key                    | Type           | Default | Description |
|-------------------------------|:--------------:|---------|-------------|
| `zbd_zombies_threshold`       | `int`          | `3`     | This number determines how many zombies need to be near a door for it to break.
| `zbd_zombies_range`           | `float`        | `2.5`   | This number determines how far the zombies need to be in range for them to be considered 'near the door'.
| `zbd_breakopendoors`          | `boolean`      | `false` | This boolean determines whether or not to break open doors.
| `zbd_delay`                   | `float`        | `2.0`   | This number determines how many seconds it takes for a door to break.
| `zbd_disable`                 | `boolean`      | `false` | This boolean decides whether to load the plugin.
| `zbd_doors_disallow`          | `List<string>` | Empty   | This array contains the rooms which should not be allowed to be broken.
| `zbd_broadcast_countdown`     | `boolean`      | `true`  | This boolean determines whether to show a countdown for when the door breaks on the players' screens.
| `zbd_broadcast_zombiesneeded` | `boolean`      | `true`  | This boolean determines whether to show how many zombies extra are needed near the door. 