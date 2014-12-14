**Using SimpleBlock**

Creates a basic block, such as an ore or a storage block. 

**Usage:**

```java
yourBlock = new SimpleBlock(Material material);
```

**Customising Methods:**

You can customise your block using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* _modId(String modId):_

Sets the modId for the block. This is very important, if you don't specify it, textures won't be located for your block, among other things. You should normally set it before any other methods.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId");
```

* _isOre():_

Sets the block as an ore. This is important for the ContentRegistry, which allows plugins to get content by type, such as "ore", "machine".

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").isOre(); 
```

* _setBeaconBase(boolean isBeaconBase):_

Sets the block as a valid beacon base block.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBeaconBase(true);
```

* _setBlockName(String blockName):_

Sets the code name of the block. Not the name that shows in-game. Also registers the block with both GameRegistry and ContentRegistry.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBlockName("your_block");
```

* _setHarvestLvl(String toolClass, int harvestLevel):_

Sets the harvest level of the block, and which tool is most effective against it.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setHarvestLvl("pickaxe", 3);
```

* _ setStackToDrop(ItemStack stackToDrop):_

Sets what itemstack will be dropped when the block is broken. Only set if the block should drop something other than itself. 

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setStackToDrop(new ItemStack(yourItem));
```

* _setTab(CreativeTabs creativetab):_

Sets which creative tab the block will appear in.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setTab(CreativeTabs.tabDecorations);
```

* _List getBlockListFromModId(String modId):_

Gets a list of all the SimpleBlock's with the specified modId. 

```java
List<SimpleBlock> blocks = SimpleBlock.getBlockListFromModId("yourModId");
for(SimpleBlock b : blocks) {
	//do something with the blocks
}
```

**Example:**

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBeaconBase(true).setStackToDrop(new ItemStack(yourItem)).setTab(CreativeTabs.tabDecorations).setBlockName("your_block");
```