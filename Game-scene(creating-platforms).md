After adding our background we need to create the platforms for our game. Ideally, these files would be generated with a level editor tool, but you can add more levels to the game by creating your own JSON files!
Create a folder data inside the src folder. Then create a file, you can name it level1.json. This will contain the level data. your level1.json should look like this:
level1.json:
```
{
    "platforms": [
        {"image": "ground", "x": 0, "y": 546},
        {"image": "grass:8x1", "x": 0, "y": 420},
        {"image": "grass:2x1", "x": 420, "y": 336},
        {"image": "grass:1x1", "x": 588, "y": 504},
        {"image": "grass:8x1", "x": 672, "y": 378},
        {"image": "grass:4x1", "x": 126, "y": 252},
        {"image": "grass:6x1", "x": 462, "y": 168},
        {"image": "grass:2x1", "x": 798, "y": 84}
    ],
    "decoration": [
        {"frame": 0, "x": 84, "y": 504}, {"frame": 1, "x": 420, "y": 504},
        {"frame": 3, "x": 672, "y": 504}, {"frame": 4, "x": 595, "y": 462},
        {"frame": 2, "x": 142, "y": 378}, {"frame": 1, "x": 168, "y": 378},
        {"frame": 0, "x": 714, "y": 336},
        {"frame": 4, "x": 420, "y": 294},
        {"frame": 1, "x": 515, "y": 126}, {"frame": 3, "x": 525, "y": 126}
    ],
    "coins": [
        {"x": 231, "y": 524}, {"x": 273, "y": 524}, {"x": 315, "y": 524}, {"x": 357, "y": 524},
        {"x": 819, "y": 524}, {"x": 861, "y": 524}, {"x": 903, "y": 524}, {"x": 945, "y": 524},
        {"x": 399, "y": 294}, {"x": 357, "y": 315}, {"x": 336, "y": 357},
        {"x": 777, "y": 357}, {"x": 819, "y": 357}, {"x": 861, "y": 357}, {"x": 903, "y": 357}, {"x": 945, "y": 357},
        {"x": 189, "y": 231}, {"x": 231, "y": 231},
        {"x": 525, "y": 147}, {"x": 567, "y": 147}, {"x": 609, "y": 147}, {"x": 651, "y": 147},
        {"x": 819, "y": 63}, {"x": 861, "y": 63}
    ],
    "hero": {"x": 21, "y": 525},
    "spiders": [{"x": 121, "y": 399}, {"x": 800, "y": 362}, {"x": 500, "y": 147}],
    "door": {"x": 169, "y": 546},
    "key": {"x": 903, "y": 105}
}
```
Subsequently we will be adding more levels to the game.

After creating the platforms, we want to load them onto the game.
- Load the level data
Phaser considers JSON files as another type of asset which can load within the game. Let's load the level data in the preload method:
```
 preload() {
 this.load.json('level:1', './assets/data/level01.json');
    // ...
};
```
Now modify create:
```
create() {
    //...
    this.loadLevel(this.cache.getJSON('level:1'));
};

loadLevel(data) {
};
```
You can check this works if you add a console.log(data) in ```loadLevel``` –and don't forget to remove it afterwards.

Spawn platform sprites
Before creating the sprites, we need to load the images that the platforms will use. As usual, we do this in the preload method:
```
preload() {
    // ...
    this.load.image('ground', './assetsimages/ground.png');
    this.load.image('grass:8x1', './assetsimages/grass_8x1.png');
    this.load.image('grass:6x1', './assetsimages/grass_6x1.png');
    this.load.image('grass:4x1', './assetsimages/grass_4x1.png');
    this.load.image('grass:2x1', './assetsimages/grass_2x1.png');
    this.load.image('grass:1x1', './assetsimages/grass_1x1.png');
};
```
Now let's spawn the platforms. The level JSON file contains a platform property with an Array of the info necessary to spawn the platforms: their position, and the image. So we just need to iterate over this Array and add new sprites to the game world:
```
loadLevel(data) {
    // spawn all platforms
    data.platforms.forEach(this.spawnPlatform, this);
};

spawnPlatform(platform) {
    this.add.sprite(platform.x, platform.y, platform.image);
};
```
If you are thinking about why we are splitting this into different methods, it's because loadLevel will become very crowded in the following steps.

Refresh your browser and you should see our platform sprites!

Checklist
- You can see platforms rendered over the background
- Make sure you are using game.add.sprite to create the platforms and not game.add.sprite