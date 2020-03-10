# Set up the project skeleton
Create a folder src and inside it a file index.js.
Run ```npm run build```.

This will generate the build folder for you.
After that create a directory/folder for the game on your computer. It should look like this:

```build
├── assets
   ├── audio
   ├── images
├── index.html
├── app.js
├── production-dependencies.js

src
└── index.js
```

We will be using npm for our local web server and this has already been included in the package.json.

## Initialise Phaser and the canvas
HTML5 games need a <canvas> element to draw graphics. Phaser can create one automatically when we initialise the game. We need to supply the ID of the element that will wrap the canvas –in our case, it will be a <div id=" game"> that we have in our index.html file. We will also be providing the canvas' dimensions (960✕600).

To do that, open ```src/index.js``` in your text editor and add the following:


``` window.onload = () => {
  const game = new Phaser.Game(960, 600, Phaser.AUTO, 'game');
};
```

You might be wondering what is this Phaser.AUTO parameter we are passing. It's to specify whether we want a 2D canvas or a WebGL canvas. By setting it to AUTO, it will try to use a WebGL canvas –for most games, it's most performant– and, when it isn't available, will fall back to use a regular 2D canvas.

Refresh your browser so you can see the changes. You should be able to see a black canvas with the dimensions we specified in the initialisation.

- Empty canvas on the screen

Checklist
Before you go ahead, make sure:

- You can access the contents of index.html in your browser (by launching a local server).
- You see a black canvas element on the screen.
All done? Then let's continue!