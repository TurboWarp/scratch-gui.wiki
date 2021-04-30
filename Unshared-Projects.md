You've probably noticed that TurboWarp can load unshared projects, and you might be concerned about that.

We want to be clear: **This is a problem with the Scratch API that's been around for years.** It's not a bug in TurboWarp. The Scratch API doesn't have access control on projects.scratch.mit.edu, the place where project data is downloaded from.

Even the official development version of Scratch can view unshared projects: https://llk.github.io/scratch-gui/develop/#1 As TurboWarp uses the exact same project loading code as Scratch, it's also able to load unshared projects the same way.