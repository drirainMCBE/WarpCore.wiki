# Welcome to the WarpCore wiki!

### WarpFactory
```php
use RoMo\WarpCore\warp\WarpFactory;

//get warp
$warp = WarpFactory::getInstance()->getWarp("warp name");

//teleport a player
$warp->teleport(pocketmine\player\Player $player);
```

### Event
You can use `PlayerWarpEvent`.
