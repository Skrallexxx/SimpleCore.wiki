**Using SimpleItem**

Creates a basic item, such as an ingot.

**Usage:**

```java
yourItem = new SimpleItem();
```

**Customising Methods:**

You can customise your item using the below methods. In most cases, they will be appended to your initialization code (above, see the example below). 

* _addToolTip(String toolTip):_

Adds a mouse-over tool-tip to the item. The string is a localisation entry key, such as "yourItem.toolTip", so there must be a localisation containing your string key.

```java
yourItem = new SimpleItem().modId("yourModId").addToolTip("yourItem.toolTip");
```

* _modId(String modId):_

Sets the modId for the item. This is very important, if you don't specify it, textures won't be located for your block, among other things. You should normally set it before any other methods.

```java
yourItem = new SimpleItem().modId("yourModId");
```

* _isIngot():_

Sets the item as an ingot. This is important for the ContentRegistry, which allows plugins to get content by type, such as "ingot", "tool", etc.

```java
yourItem = new SimpleItem().modId("yourModId").isIngot();
```

* _setTab(CreativeTabs creativetab):_

Sets which creative tab the item will appear in.

```java
yourItem = new SimpleItem().modId("yourModId").setTab(CreativeTabs.tabDecorations);
```

* _setUnlocalizedName(String unlocalizedName):_

Sets the code name of the item. Not the name that shows in-game. Also registers the item with both GameRegistry and ContentRegistry.

```java
yourItem = new SimpleItem().modId("yourModId").setUnlocalizedName("your_item");
```

* _List<SimpleItem> getItemListFromModId(String modId):_

Gets a list of all the SimpleItem's with the specified modId.

```java
List<SimpleItem> items = SimpleItem.getItemListFromModId("yourModId");
for(SimpleItem i : items) {
//do something with the items
}
```

**Example**
```java
yourItem = new SimpleItem().modId("yourModId").addToolTip("yourItem.toolTip").isIngot().setTab(CreativeTabs.tabDecorations).setUnlocalizedName("your_item");
```