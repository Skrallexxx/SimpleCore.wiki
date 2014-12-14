**Using SimpleArmor**

Creates a basic armor item, such as the Copper Chestplate. Note that this won't include any methods that are already detailed in the [SimpleItem](https://github.com/AleXndrTheGr8st/SimpleCore/wiki/Using-SimpleItem) wiki page.

**Usage:**

```java
yourArmorItem = new SimpleArmor(ArmorMaterial material, int renderer, int slotnumber);
```

Where slotnumber is the armor slot the item will go in. 0 = helmet, 1= chestplate, 2 = leggings, 3 = boots.

**Customising Methods:**

You can customise your item using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* _setType(String armorType):_

Sets the type of the armor, such as "copper" or "mythril". This is important, as it is used to determine the armor textures.

```java
yourArmorItem = new SimpleArmor(yourArmorMaterial, yourRenderer, 0).modId("yourModId").setType("yourArmorType");
```

**Example:**

```java
yourArmorItem = new SimpleArmor(yourArmorMaterial, yourRenderer, 1).modId("yourModId").setType("yourArmorType").setTab(CreativeTabs.tabCombat).setUnlocalizedName("your_armor_item");
```