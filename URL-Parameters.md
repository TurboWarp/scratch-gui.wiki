It's possible to control some TurboWarp settings from the URL. You do this by putting a `?` followed by various options described below.

**These parameters must go before the project ID.**

Just follow the examples and you won't mess it up.

## Combining Options

Separate each option with an `&`, for example:

https://turbowarp.org/?60fps&username=ExampleUsername#12785898

## `60fps`

The `60fps` option can be used to enable 60 FPS mode.

https://turbowarp.org/?60fps#15832807

## `fps` (not available yet, will be soon)

The `fps` option can be used to control the framerate.

https://turbowarp.org/?fps=60#15832807

## `username`

The `username` option controls the initial value of the username block.

https://turbowarp.org/?username=ExampleUsername#12785898

## `hqpen`

The `hqpen` option can be used to enable [High Quality Pen](https://github.com/TurboWarp/scratch-gui/wiki/Advanced-Settings#high-quality-pen) by default.

https://turbowarp.org/?hqpen#313431210

## `turbo` (not available yet, will be soon)

The `turbo` option can be used to enable Turbo Mode by default.

https://turbowarp.org/?turbo#15832807

## `stuck` (not available yet, will be soon)

The `stuck` option can be used to enable Warp Timer/Stuck Checking by default.

https://turbowarp.org/?stuck

## `cloud_host`

The `cloud_host` option lets you change the cloud variable server that TurboWarp will connect to, for example:

https://turbowarp.org/?cloud_host=wss://clouddata.turbowarp.org#12785898

Inclusion of `ws://` or `wss://` is optional but recommended. `wss://clouddata.turbowarp.org` is the default cloud data server used by TurboWarp, so this example doesn't actually change anything. Keep in mind that because TurboWarp uses HTTPS, insecure ws:// servers may not work. (localhost is generally exempt from this rule)