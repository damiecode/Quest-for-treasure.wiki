To confirm when we click on play it takes us to the game scene let us add our background image for the game. We will add this to the gameScene.js file.
```
import Phaser from 'phaser';

export default class extends Phaser.Scene {
  constructor() {
    super({ key: 'GameScene' });
  }

  preload() {
    this.load.image('background', './assets/images/background.png');
  }

  create() {
    this.add.image(0, 0, 'background').setOrigin(0, 0);
  }
}
```