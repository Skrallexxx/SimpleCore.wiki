**Using SimpleBlock**

Creates a basic block, such as an ore or a storage block. 

*Usage:*

```java
yourBlock = new SimpleBlock(Material material);
```

*Customising Methods:*

You can customise your block using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* __modId(String modId):__

Sets the modId for the block. This is very important, if you don't specify it, textures won't be located for your block, among other things. You should normally set it before any other methods.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId");
```

* __isOre():__

Sets the block as an ore. This is important for the ContentRegistry, which allows plugins to get content by type, such as "ore", "machine".

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").isOre(); 
```

* __setBeaconBase(boolean isBeaconBase):__

Sets the block as a valid beacon base block.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBeaconBase(true);
```

* __setBlockName(String blockName):__

Sets the code name of the block. Not the name that shows in-game. Also registers the block with both GameRegistry and ContentRegistry.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBlockName("your_block");
```

* __setHarvestLvl(String toolClass, int harvestLevel):__

Sets the harvest level of the block, and which tool is most effective against it.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setHarvestLvl("pickaxe", 3);
```

* __ setStackToDrop(ItemStack stackToDrop):__

Sets what itemstack will be dropped when the block is broken. Only set if the block should drop something other than itself. 

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setStackToDrop(new ItemStack(yourItem));
```

* __setTab(CreativeTabs creativetab):__

Sets which creative tab the block will appear in.

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setTab(CreativeTabs.tabDecorations);
```

* __List getBlockListFromModId(String modId):__

Gets a list of all the SimpleBlock's with the specified modId. 

```java
List<SimpleBlock> blocks = SimpleBlock.getBlockListFromModId("yourModId");
for(SimpleBlock b : blocks) {
	//do something with the blocks
}
```

*Example:*

```java
yourBlock = new SimpleBlock(Material.iron).modId("yourModId").setBeaconBase(true).setStackToDrop(new ItemStack(yourItem)).setTab(CreativeTabs.tabDecorations).setBlockName("your_block");
```