**Using SimpleBow**

Creates a bow item, such as the Mythril Bow. Note that this won't include any methods that are already detailed in the [SimpleItem](https://github.com/AleXndrTheGr8st/SimpleCore/wiki/Using-SimpleItem) wiki page.

**Usage:**

```java
yourBowItem = new SimpleBow(int maxDamage);
```

**Customising Methods:**

You can customise your item using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* _setEffect(SimpleBowEffects effect):_

Sets an effect on the bow that DOESN'T require a modifier. See the SimpleBowEffects class for all the different effects and their modifier requirements. Can be called more than once to add multiple effects.

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setEffect(SimpleBowEffects.flameEffect);
```

* _setEffect(SimpleBowEffects effect, float modifier):_

Sets an effect on the bow that requires a NON-INTEGER modifier. See the SimpleBowEffects class for all the different effects and their modifier requirements. Can be called more than once to add multiple effects.

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setEffect(SimpleBowEffects.damageEffect, 3.0F);
```

* _setEffect(SimpleBowEffects effect, int modifier):_

Sets an effect on the bow that requires an INTEGER modifier. See the SimpleBowEffects class for all the different effects and their modifier requirements. Can be called more than once to add multiple effects.

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setEffect(SimpleBowEffects.efficiencyEffect, 95);
```

* _setRepairMaterial(ItemStack repairMaterial):_

Sets the repair material for the bow. This is the item/block that, when placed in an anvil with the bow, will repair the bow.

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setRepairMaterial(new ItemStack(yourItem));
```

* _setTextures(String bowTypeName):_

Sets the icons for the bow. There should be 4 icons for each draw-back stage, name "bowTypeName_0.png", "bowTypeName_1.png", "bowTypeName_2.png", "bowTypeName_3.png".

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setTextures("your_bow");
```

* _setZoomAmount(float zoomAmount):_

Sets the zoom amount of the bow. Default is 0.22F.

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setZoomAmount(0.35F);
```

**Example:**

```java
yourBowItem = new SimpleBow(1000).modId("yourModId").setTextures("your_bow")
	.setRepairMaterial(new ItemStack(yourItem)).setZoomAmount(0.35F)
	.setEffect(SimpleBowEffects.damageEffect, 1.5F)
	.setEffect(SimpleBowEffects.efficiencyEffect, 50)
	.setEffect(SimpleBowEffects.flameEffect);
```