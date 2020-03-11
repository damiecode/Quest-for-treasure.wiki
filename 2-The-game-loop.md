The game loop is the core of every game. It's what allows us to update the game logic and render the graphics every frame –hopefully 60 times per second.

Inside the src folder, we are going to create a bunch of files. These files are what we will use to build the game. The first file we will create is a ```config.js``` file. This file will contain the basic configuration of the game. That is the width and weight and also if you want to add fonts to your project or use local storage. All this go into your config file. Your config file should look like this:

```
import Phaser from 'phaser';

export default {
  type: Phaser.AUTO,
  parent: 'content',
  width: 960,
  height: 600,
};
```
You might be wondering what is this Phaser.AUTO parameter we are passing. It's to specify whether we want a 2D canvas or a WebGL canvas. By setting it to AUTO, it will try to use a WebGL canvas –for most games, it's most performant– and, when it isn't available, will fall back to use a regular 2D canvas. Also, the parent where I put content. That goes in the HTML file as the id of the main div. It is to tell the game that all the content of the game should be enclosed in the div. Your HTML file should look like this:
```
<!DOCTYPE html>
<html class="no-js">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title></title>
    <meta name="description" content="">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <div id='content'></div>
    <script src="app.js"></script>
    <script src="production-dependencies.js"></script>
  </body>
</html>
```
Next still inside the src folder, create a scene folder. This folder is going to hold all our various scenes. In total we will have 5 to 6 scenes. The boot, preloader, options, title and game scene. We might also have the credits scene if we want to but lets move ahead first.