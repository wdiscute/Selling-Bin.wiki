# The basics

If you wish to customize a datapack it's best to start with one of the premade built-in ones to guarantee you have the correct folder structure setup correctly.

The main 2 files you'll want to edit are under `data/selling_bin/data_maps/item/selling_bin_currencies.json` and `data/selling_bin/data_maps/item/selling_bin_value.json` 

## Examples

First let's add a few currencies to the `selling_bin_currencies.json`

```
{
  "values": {
    "minecraft:emerald": 100,
    "minecraft:emerald_block": 900,
    "minecraft:diamond": 1500,
    "minecraft:netherite_ingot": 30000
  }
}
```

The selling bin works through a value system. A value is calculated for the item, which can be converted into any of the currencies registered. In the example above selling a fish for 20 value will award you 0.2 emeralds, or 0.00066666666 of a netherrite ingot.

Once a currency has been added we can now add sellable items under the `selling_bin_value.json` file.

Currencies have an optional translation key to allow for the use of plural of words!

The translation key used is the same as the normal translation key for the item or block, with `.plural` added at the end.

The mod comes with the following translation keys built-in to support the built-in emerald currency datapack

```
  "item.minecraft.emerald.plural" : "Emeralds",
  "block.minecraft.emerald_block.plural" : "Emerald Blocks"
```

![](https://github.com/user-attachments/assets/2b646ca0-7ec7-4af1-b029-656786c84c86)

As you can see, the text which would usually be "Emerald" and "Block of Emerald" are instead translated to "emeralds" and "emerald blocks




```
{
  "values": {
    "minecraft:cake": {
      "base_value": 200,
      "processors": []
    }
  }
}
```

In the above example we add the item `minecraft:cake` as a sellable item with a base value of 200.

We can now `/reload` and check our selling in in-game using EMI

![](https://github.com/user-attachments/assets/d0eba769-d505-4e11-aa97-d963e8b1f521)

![](https://github.com/user-attachments/assets/b757d745-36cf-4cd4-a2d6-b0a8845bce0b)

# Processors

Processors allow you to modify the value of an item based on that it's NBT (durability, enchantments, etc), and outside sources such as the player selling, world (weather, daytime, dimention etc).

There are a few built-in processors you can pick from, which may contain additional optional fields to further customize the processor.

To add a processor to a sellable item entry simply add it on the `procesors` element in the json, like so:

```
{
  "values": {
    "minecraft:cake": {
      "base_value": 200,
      "processors": []
    },

    "minecraft:stone_sword": {
      "base_value": 200,
      "processors": [
        {
          "type" : "selling_bin:durability_processor"
        }
      ]
    }
  }
}
```

A stone sword is now a sellable item which has it's sell value scaled based on the remaining durability.

![](https://github.com/user-attachments/assets/f59bfc4d-d534-45ce-84c7-33162a18ce1b)

## List of built-in processors

``

# Making Your Own Processor



