**Using SimpleAxe**

Creates a axe item, such as the Copper Axe. Note that this won't include any methods that are already detailed in the [SimpleItem](https://github.com/AleXndrTheGr8st/SimpleCore/wiki/Using-SimpleItem) wiki page.

**Usage:**

```java
yourAxeItem = new SimpleAxe(ToolMaterial material);
```

**Customising Methods:**

You can customise your item using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* _setEffect(Enchantment enchantment, int level):_

Adds an enchantment to the item when it is created.

```java
yourAxeItem = new SimpleAxe(yourToolMaterial).modId("yourModId").setEffect(Enchantment.efficiency, 1);
```

**Example:**
```java
yourAxeItem = new SimpleAxe(yourToolMaterial).modId("yourModId").setEffect(Enchantment.efficiency, 1).setUnlocalizedName("your_axe_item");
```