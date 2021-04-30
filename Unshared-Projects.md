You've probably noticed that TurboWarp can load unshared projects, and you might be concerned about that.

We want to be clear: **This is a problem with the Scratch API that's been around for years.** It's not a bug in TurboWarp. The Scratch API doesn't have access control on projects.scratch.mit.edu, the place where project data is downloaded from.

Even the official development version of Scratch can view unshared projects: https://llk.github.io/scratch-gui/develop/#1 As TurboWarp uses the exact same project loading code as Scratch, it's also able to load unshared projects the same way.

## I don't want people to see my unshared projects

Don't share the project ID (the numbers in the project URL) with anyone. If you already have, **save a copy of the project** and delete everything from the original project. **Deleting a project through the My Stuff page (even deleting it "permanently") is not enough. You must manually clear everything from the project.** Keep in mind that if the project's already public, it's possible that someone has already downloaded it to their computer.
