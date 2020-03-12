After adding our background we need to create the platforms for our game. Ideally, these files would be generated with a level editor tool, but you can add more levels to the game by creating your own JSON files!
Create a folder data inside the src folder. Then create a file, you can name it level0.json. This will contain the level data. your level0.json should look like this:
```
{
    "platforms": [
        {"image": "ground", "x": 0, "y": 546},
        {"image": "grass:4x1", "x": 420, "y": 420}
    ],
    "decoration": [
        {"frame": 2, "x": 630, "y": 504},
        {"frame": 2, "x": 663, "y": 504},
        {"frame": 2, "x": 697, "y": 504},
        {"frame": 3, "x": 756, "y": 504},
        {"frame": 1, "x": 84, "y": 504},
        {"frame": 0, "x": 252, "y": 504},
        {"frame": 4, "x": 462, "y": 378}
    ],
    "coins": [
        {"x": 147, "y": 525}, {"x": 189, "y": 525},
        {"x": 399, "y": 399}, {"x": 357, "y": 420}, {"x": 336, "y": 462},
        {"x": 819, "y": 525}, {"x": 861, "y": 525}, {"x": 903, "y": 525}
    ],
    "hero": {"x": 21, "y": 525},
    "spiders": [
    ],
    "door": {"x": 231, "y": 546},
    "key": {"x": 525, "y": 336}
}
```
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
Subsequently we will be adding more levels to the game