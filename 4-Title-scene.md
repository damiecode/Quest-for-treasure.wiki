The title scene shows the different options for the game. you can either click on play or options for different options you want in the game.
the title scene should look like this:
```
import 'phaser';
import config from '../config';

export default class TitleScene extends Phaser.Scene {
  constructor() {
    super('TitleScene');
  }

  create() {
    this.gameButton = this.add.sprite(100, 200, 'blueButton1').setInteractive();
    this.centerButton(this.gameButton, 1);

    this.gameText = this.add.text(0, 0, 'Play', {
      fontSize: '32px',
      fill: '#fff',
    });
    this.centerButtonText(this.gameText, this.gameButton);

    this.gameButton.on(
      'pointerdown',
      (pointer) => {
        this.scene.start('GameScene');
      },
    );

    this.optionsButton = this.add
      .sprite(300, 200, 'blueButton1')
      .setInteractive();
    this.centerButton(this.optionsButton);

    this.optionsText = this.add.text(0, 0, 'Options', {
      fontSize: '32px',
      fill: '#fff',
    });
    this.centerButtonText(this.optionsText, this.optionsButton);

    this.optionsButton.on(
      'pointerdown',
      (pointer) => {
        this.scene.start('OptionsScene');
      },
    );
  }

  centerButton(gameObject, offset = 0) {
    Phaser.Display.Align.In.Center(
      gameObject,
      this.add.zone(
        config.width / 2,
        config.height / 2 - offset * 100,
        config.width,
        config.height,
      ),
    );
  }

  centerButtonText(gameText, gameButton) {
    Phaser.Display.Align.In.Center(gameText, gameButton);
  }
}
```

The first part is for the game and while the second one is for the options.
Then the other parts are to design the button and put it in the centre of the screen and also align the text in the centre.
Now we have to update our index.js file like this:
```

import Phaser from 'phaser';

import BootScene from './scenes/bootScene';
import PreloaderScene from './scenes/preloaderScene';
import TitleScene from './scenes/titleScene';

import config from './config';

const gameConfig = Object.assign(config, {
  scene: [BootScene, PreloaderScene, TitleScene],
});

class Game extends Phaser.Game {
  constructor() {
    super(gameConfig);
  }
}

window.game = new Game();
```