Embedding TurboWarp is very similar to how you embed Scratch 3.

Here's the code to do it:

```html
<iframe src="https://turbowarp.org/414716080/embed" width="499" height="416" allowtransparency="true" frameborder="0" scrolling="no" allowfullscreen></iframe>
```

Replace `414716080` with the ID of your project. Change width and height to match your needs. The player will automatically resize to fit.

## URL parameters

All [standard URL Parameters](https://github.com/TurboWarp/scratch-gui/wiki/URL-Parameters) are still available. They must be put after `embed.html` and before the `#<PROJECT_ID>`, for example: https://turbowarp.org/embed.html?fps=60#15832807

### Autoplay

Embeds also support the `autoplay` parameter, which will automatically hit the green flag when the project is loaded. For example: https://turbowarp.org/embed.html?autoplay#15832807

Note that audio may not work until the user interacts with the project (for example, clicking). This is a restriction imposed by browsers, there is nothing TurboWarp can do to work around this.