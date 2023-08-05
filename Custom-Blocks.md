## [Basics](#basics)
Registering a custom block can either be done with or without a model using the CustomiesBlockFactory class. Without a model all you need to do is register the block by providing a Closure and the identifier of the block.

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\Block;
use pocketmine\block\BlockTypeIds;


// ...

public function onEnable(): void {
    $block_identifier = new BlockIdentifier(BlockTypeIds::newId());
    $block_name = "Example Block";  // Edit it as required
    $block_type_info = new BlockTypeInfo(new BlockBreakInfo(hardness: 1));  // Edit hardness value as required
    $command_bar_id = "customies:example_block";  // Edit it as required

    // Register the block to the block factory
    CustomiesBlockFactory::getInstance()->registerBlock(
        static fn() => new Block($block_identifier, $block_name, $block_type_info),
        $command_bar_id
    );
}

// ...
```

> It is important to note that the provided closure is shared across threads, meaning you cannot use any variables that are not serializable types defined outside the scope of the closure.

## [Getting a Block](#getting-a-block)

To get a custom block you need to use the CustomiesBlockFactory instead of the regular block factory so you can get the block from the custom identifier instead of a numeric id.
```php
$command_bar_id = "customies:example_block";
$block = CustomiesBlockFactory::getInstance()->get($command_bar_id);
```

## [Using Custom Models](#using-custom-models)

If your block contains a different model, you can provide a Model as the 5th argument. A model requires the following:

* Materials: Array of materials that define how the texture is applied to specific faces
* Texture: Name of the texture to apply to the model
* Origin: The origin point of the selection box. Vector3(0, 0, 0) is the top right corner of the block
* Size: The size of the block in pixels. This must be between Vector3(0, 0, 0) and Vector3(16, 16, 16) as the client does not support blocks being larger than this.

```php

use customiesdevs\customies\block\CustomiesBlockFactory;
use customiesdevs\customies\block\Material;
use customiesdevs\customies\block\Model;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\math\Vector3;

// ...

public function onEnable(): void {
        $block_identifier = new BlockIdentifier(BlockTypeIds::newId());
        $block_name = "Example Block";  // Edit it as required
        $block_type_info = new BlockTypeInfo(new BlockBreakInfo(hardness: 1));  // Edit hardness value as required
        $command_bar_id = "customies:example_block";  // Edit it as required

        #Create a new material (texture) instance
        $texture_indentifier = "example" #As defined in RP ex. "texture_data": { "example": { "textures": "textures/blocks/example.png" } }
	$material = new Material(Material::TARGET_ALL, $texture_indentifier, Material::RENDER_METHOD_ALPHA_TEST);
        
        #Create a new model instance
        $model_identifier = "geometry.example"; #As defined in RP ex. "identifier": "geometry.example",
	$model = new Model([$material], $model_identifier, new Vector3(-8, 0, -8), new Vector3(16, 16, 16));

        #Register the custom block
	CustomiesBlockFactory::getInstance()->registerBlock(
        static fn() => new Block($block_identifier, $block_name, $block_type_info),
        $command_bar_id,
        $model, #this is the custom model for the block it should up to 16x16
    );
}

// ...

```
More information about materials and the different properties can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference).

## [Creative Inventory](#creative-inventory)
If you want add the block to the creative inventory, you can provide a CreativeInventoryInfo as the 4th argument. This contains the following:

* Category: The base category to show the item in, for example CreativeInventoryInfo::CATEGORY_NATURE will put the item in the nature category
* Group: The group to put the item in inside of the category, for example CreativeInventoryInfo::GROUP_WOOD will put the item at the end of the wood group.

```php

use customiesdevs\customies\block\CustomiesBlockFactory;
use customiesdevs\customies\block\Material;
use customiesdevs\customies\block\Model;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\math\Vector3;

// ...

public function onEnable(): void {
        $block_identifier = new BlockIdentifier(BlockTypeIds::newId());
        $block_name = "Example Block";  // Edit it as required
        $block_type_info = new BlockTypeInfo(new BlockBreakInfo(hardness: 1));  // Edit hardness value as required
        $command_bar_id = "customies:example_block";  // Edit it as required

        #Create a new material (texture) instance
        $texture_indentifier = "example" #As defined in RP ex. "texture_data": { "example": { "textures": "textures/blocks/example.png" } }
	$material = new Material(Material::TARGET_ALL, $texture_indentifier, Material::RENDER_METHOD_ALPHA_TEST);
        
        #Create a new model instance
        $model_identifier = "geometry.example"; #As defined in RP ex. "identifier": "geometry.example",
	$model = new Model([$material], $model_identifier, new Vector3(-8, 0, -8), new Vector3(16, 16, 16));

        #Define Inventory category and group
        $creativeInfo = new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_NATURE, CreativeInventoryInfo::GROUP_WOOD);

        #Register the custom block
	CustomiesBlockFactory::getInstance()->registerBlock(
        static fn() => new Block($block_identifier, $block_name, $block_type_info),
        $command_bar_id,
        $model, #this is the custom model for the block it should up to 16x16
        $creativeInfo #this is the creative info
        );
}

// ...

```

## [Updating from v1.1.0 -> v1.2.x](#updating)
 
```diff
use customiesdevs\customies\block\CustomiesBlockFactory;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;

// ...

public function onEnable(): void {

-	CustomiesBlockFactory::getInstance()->registerBlock(Block::class, "customies:example_block", "Example Block", new BlockBreakInfo(1)); #v1.0.7
-	CustomiesBlockFactory::getInstance()->registerBlock(static fn(int $id) => new Block(new BlockIdentifier($id, 0), "Example Block", new BlockBreakInfo(1))); #v1.1.0
+       CustomiesBlockFactory::getInstance()->registerBlock( static fn() => new Block($block_identifier, $block_name, $block_type_info), $command_bar_id, $model, $creativeInfo);
}

// ...

```
For support with the Customies API, you [ join our Discord](https://discord.gg/Tm6wGxWqgh).  Copyright © 2022 CustomiesDevs/Customies