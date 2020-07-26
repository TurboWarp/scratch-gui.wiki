These are the instructions for setting up the TurboWarp development environment on your own computer.

Make a folder for TurboWarp -- there's going to be a lot of repositories. It will be quite big (possibly gigabytes) so make sure you have enough space and aren't on a metered connection.

Clone all the repositories:

```
git clone https://github.com/TurboWarp/scratch-gui
git clone https://github.com/TurboWarp/scratch-vm
git clone https://github.com/TurboWarp/scratch-render
```

Install dependencies

```
cd scratch-gui
npm ci
cd ..
cd scratch-vm
npm ci
cd ..
cd scratch-render
npm ci
cd ..
```

Perform linking

```
cd scratch-vm
npm link
cd ..
cd scatch-render
npm link
cd ..
```

Link them to your scratch-gui

```
cd scratch-gui
npm link scratch-vm
npm link scratch-render
```
