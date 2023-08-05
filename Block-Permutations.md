>It is important to note that permutations are a very complex system, at least compared to the rest of the Customies API. For support with the Customies API, you can [join our Discord](https://discord.gg/Tm6wGxWqgh).

## [What are permutations?](#what-are-permutations)
In Minecraft, permutations are a way for a single block to behave different based on server-side data. Without permutations, a block can only have one possible state and behave similar to a dirt block. With permutations however, you can change the model or rotation of the same block to emulate the behaviour of a crop or a door etc.

## [How do they work?](how-do-they-work)
When creating a block with permutations, there are two important sets of data that you must provide. The first is an array of block properties. Each block can have multiple block properties, and each one has a name and an array of all its possible values. The second set of data is an array of permutations which uses the block properties in molang queries to provide different block components for each different state. Both of these are sent to the client so it knows how to render every possible combination of the block.

## [Rotating Blocks](rotating-blocks)
Customies includes a built-in `RotatableTrait` which can be used to implement horizontal rotations for your block. You do not need to write any extra code for it to function, and can easily be followed as an example of how permutations should be created.
1. Create a block that extends the base block class, implements Permutable and use RotatableTrait
```php
use customiesdevs\customies\block\permutations\Permutable;
use customiesdevs\customies\block\permutations\RotatableTrait;
use pocketmine\block\Block;
use pocketmine\block\BlockBreakInfo; 
use pocketmine\block\BlockIdentifier; 
use pocketmine\block\BlockTypeIds;  
use pocketmine\block\BlockTypeInfo;

class ExampleBlock extends Block implements Permutable{
    use RotatableTrait;

    public function __construct() {
        $block_identifier = new BlockIdentifier(BlockTypeIds::newId());
        $block_name = "Example Block";  // Edit it as required
        $block_type_info = new BlockTypeInfo(new BlockBreakInfo(hardness: 1));  // Edit hardness value as required

        parent::__construct($block_identifier, $block_name, $block_type_info);
    }
// ...
}

```

## [Creating Your Own Permutations](#creating-your-own-permutations)
To get started with adding permutations to your block, you must first implement the Permutable interface. This interface requires you to implement all the methods necessary for permutations to function for a block. To help understand how permutations work, code from RotatableTrait will be used as examples, and we will add it to our new ExampleBlock. 

I will just add to the `ExampleBlock` class the methods: `getBlockProperties()`, `getPermutations()`, `getCurrentBlockProperties()` that Customies provide, then I will use the explanation provided for Customies team in the previous wiki version. I will also add a comment explanation to the relevants method for you as a developer to modify/implement the permutation block.  

In this example, ExampleBlock model front side faces the north. The permutations are implemented so the block's frontal face always sees the opposite facing direction of the player, with this, the player can control what direction should the block face by looking at a specific direction when placing it.

```php
namespace manugranados\My_plugin\Block
use customiesdevs\customies\block\permutations\Permutable;
use customiesdevs\customies\block\permutations\RotatableTrait;
use pocketmine\block\Block;
use pocketmine\block\utils\HorizontalFacingTrait;
use pocketmine\data\bedrock\block\convert\BlockStateReader;
use pocketmine\data\bedrock\block\convert\BlockStateWriter;
use pocketmine\item\Item;
use pocketmine\math\Facing;
use pocketmine\math\Vector3;
use pocketmine\nbt\tag\CompoundTag;
use pocketmine\player\Player;
use pocketmine\world\BlockTransaction;
use pocketmine\block\BlockTypeInfo;
use pocketmine\block\BlockTypeIds;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockBreakInfo;
use customiesdevs\customies\block\permutations\BlockProperty;
use customiesdevs\customies\block\permutations\Permutation;


class ExampleBlock extends Block implements Permutable{
    use RotatableTrait;

    public function __construct() {
        $block_identifier = new BlockIdentifier(BlockTypeIds::newId());
        $block_name = "Example Block";  // Edit it as required
        $block_type_info = new BlockTypeInfo(new BlockBreakInfo(hardness: 1));  // Edit hardness value as required

        parent::__construct($block_identifier, $block_name, $block_type_info);
    }
   public function getBlockProperties(): array {
        return [
            new BlockProperty("customies:rotation", [2, 3, 4, 5]),
            #Facing directions
            // 2 -> North
            // 3 -> South
            // 4 -> West
            // 5 -> East
        ];
    }
/**
	 

    * @return Permutation[]
    In this method, when are going to transform (rotate) the ExampleBlock in its own y axis based on its rotation property 
    In this example, customies:rotation is set based on the player facing direction when the block is placed.
    */
    public function getPermutations(): array {
		return [
                        #when the block rotation is 2 (the player was facing north when placing the block)
			(new Permutation("q.block_property('customies:rotation') == 2")) 
				->withComponent("minecraft:transformation", CompoundTag::create()
					->setInt("RX", 0)
					->setInt("RY", 90) # We rotate the block 180 degrees, however, we need to divide it by 2 so 180/2 = 90
					->setInt("RZ", 0)
					->setFloat("SX", 1.0)
					->setFloat("SY", 1.0)
					->setFloat("SZ", 1.0)
					->setFloat("TX", 0.0)
					->setFloat("TY", 0.0)
					->setFloat("TZ", 0.0)),
  #Here the player was facing (3) south when placing the block we don't need to rotate the block.
  #It's because the block already facing the north (the opposite facing direction of the player)
			(new Permutation("q.block_property('customies:rotation') == 3"))
				->withComponent("minecraft:transformation", CompoundTag::create()
					->setInt("RX", 0)
					->setInt("RY", 0) 
					->setInt("RZ", 0)
					->setFloat("SX", 1.0)
					->setFloat("SY", 1.0)
					->setFloat("SZ", 1.0)
					->setFloat("TX", 0.0)
					->setFloat("TY", 0.0)
					->setFloat("TZ", 0.0)),
 #Here the player was facing (4)west when placing the block. We need to rotate it whether 270 degrees from north to west or -90 degrees from north to east.
 # Which, will bring the north face to the opposite facing direction of the player (east)
			(new Permutation("q.block_property('customies:rotation') == 4"))
				->withComponent("minecraft:transformation", CompoundTag::create()
					->setInt("RX", 0)
					->setInt("RY", -45) # Faster to do it with -90 degrees, so -90/2 = -45
					->setInt("RZ", 0)
					->setFloat("SX", 1.0)
					->setFloat("SY", 1.0)
					->setFloat("SZ", 1.0)
					->setFloat("TX", 0.0)
					->setFloat("TY", 0.0)
					->setFloat("TZ", 0.0)),
 #Here the player was facing (5) east when placing the block. We need to rotate it whether 90 degrees from north to west or -270 degrees from north to east.
 # Which, will bring the north face to the opposite facing direction of the player (weast)
			(new Permutation("q.block_property('customies:rotation') == 5"))
				->withComponent("minecraft:transformation", CompoundTag::create()
					->setInt("RX", 0)
					->setInt("RY", 45) #Faster with 90 degrees so 90/2 = 45
					->setInt("RZ", 0)
					->setFloat("SX", 1.0)
					->setFloat("SY", 1.0)
					->setFloat("SZ", 1.0)
					->setFloat("TX", 0.0)
					->setFloat("TY", 0.0)
					->setFloat("TZ", 0.0)),
		];
	}
    public function getCurrentBlockProperties(): array {
		return [$this->facing];
	}

    protected function writeStateToMeta(): int {
		return Permutations::toMeta($this);
	}
    public function readStateFromData(int $id, int $stateMeta): void {
		$blockProperties = Permutations::fromMeta($this, $stateMeta);
		$this->facing = $blockProperties[0] ?? Facing::NORTH;
	}
    public function getStateBitmask(): int {
		return Permutations::getStateBitmask($this);

/*
Finally, we override the place method so we take the facing direction of the player and we set its value to the facing property of our block, which then will allow the application of conditional rotation
*/  
         public function place(BlockTransaction $tx, Item $item, Block $blockReplace, Block $blockClicked, int $face, Vector3 $clickVector, ? 
          Player $player = null): bool {
          #If the player is not null
          if($player !== null) {
            #Set the block-facing property to the HorizontalFacing of the player
            $this->facing = $player->getHorizontalFacing();
          }
          return parent::place($tx, $item, $blockReplace, $blockClicked, $face, $clickVector, $player);
    }
}

```

The result of this is as shown in the next image:

<img src="https://raw.githubusercontent.com/manugrana2/Customies/master/permutations%20exp.png" alt="Permutations Explanation" width="600"/>

In the image above, we see that while both blocks were placed by the player facing south, north, west, or east, without permutations the block only faces north. On the other side, with permutations, the right side block only faces north when player was facing south.
