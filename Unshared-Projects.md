You've probably noticed that TurboWarp can load unshared projects, and you might be concerned about that.

To be clear: **This is a problem with the Scratch API that's been around for years. It's not a bug in TurboWarp.**

Even the official development version of Scratch GUI can view unshared projects: https://llk.github.io/scratch-gui/develop/#1

As TurboWarp uses the exact same project loading code as Scratch, it's also able to load unshared projects the same way.

## I don't want people to see my unshared projects

If you want your projects to remain private, don't share the project ID (the numbers in the project URL) with anyone you don't trust. That means you need to be careful not to sure links or screenshots of your project that include the URL bar.

If the project ID has already been leaked, save a copy of the project (File > Save as a copy) and delete everything from the original project.  **Deleting a project through the My Stuff page (even emptying the trash) is not enough.** You must manually clear everything from the project. Keep in mind that if the project ID is already public, it's possible that someone has already downloaded it to their computer.

If you're reading this, you may as download a backup of the project to your computer for safekeeping so that you don't have to learn the importance of backups the hard way.

## Couldn't you fix it?

It would be possible to make TurboWarp not load unshared projects, but it wouldn't fix the root cause and people would still view them just as easily as before by using the official Scratch GUI development build or [any other tool](https://www.google.com/search?hl=en&q=unshared%20project%20viewer%20scratch).

## Why is project ID 1 like that?

Curious people have typed in https://turbowarp.org/1 and found a strange project. That's just what the Scratch API returns when you ask for the project with ID 1. We don't know why it's like this either. All we know is that it was last editing in spring 2019 with Scratch 3. The *real* first project on Scratch has likely been lost to time.

## The project is shared, why am I seeing this link?

The project may have been shared very recently or there was a temporary outage. Let me know on [Scratch](https://scratch.mit.edu/users/GarboMuffin/#comments) if it doesn't resolve itself automatically.
