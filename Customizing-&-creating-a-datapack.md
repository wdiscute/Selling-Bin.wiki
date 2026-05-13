# The basics

If you wish to customize a datapack it's best to start with one of the premade built-in ones to guarantee you have the correct folder structure setup correctly. I recommend you first copy across a built-in one to make sure it works before you start changing the files. The built-in datapacks can be found here, alongside a ZIP for easy of use https://github.com/wdiscute/Selling-Bin/tree/main/src/main/resources/built_in_datapacks

The main 2 files you'll want to edit are under `data/selling_bin/data_maps/item/selling_bin_currencies.json` and `data/selling_bin/data_maps/item/selling_bin_value.json` 

# Video Tutorial

I've published a quick video tutorial that goes over how to enable the built-in datapacks and how to make your own.

[![Youtube Tutorial](https://img.youtube.com/vi/WIstGPUS-P4/0.jpg)](https://www.youtube.com/watch?v=WIstGPUS-P4)

## Currencies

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

The selling bin works through a value system. A value is calculated for the item, which can be converted into any of the currencies registered. In the example above selling a fish for 20 value will award you 0.2 emeralds, or 0.00066666666 of a netherite ingot.

Currencies have an optional translation key to allow for the use of plural of words!

The translation key used is the same as the normal translation key for the item or block, with `.plural` added at the end.

The mod comes with the following translation keys built-in to support the built-in emerald currency datapack

```
  "item.minecraft.emerald.plural" : "Emeralds",
  "block.minecraft.emerald_block.plural" : "Emerald Blocks"
```

![](https://github.com/user-attachments/assets/2b646ca0-7ec7-4af1-b029-656786c84c86)

As you can see, the text which would usually be "Emerald" and "Block of Emerald" are instead translated to "Emeralds" and "Emerald Blocks".

## Sellable Items

Once a currency has been added we can now add sellable items under the `selling_bin_value.json` file.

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

We can now `/reload` and check our selling bin in in-game using EMI

![](https://github.com/user-attachments/assets/d0eba769-d505-4e11-aa97-d963e8b1f521)

![](https://github.com/user-attachments/assets/b757d745-36cf-4cd4-a2d6-b0a8845bce0b)

# Processors

> [!NOTE] 
> 🛑 You can add several processors! They are run in the order added which may be important for multiplicative processors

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

If you wish to inspect the inner workings of the processors you can check them out here: https://github.com/wdiscute/Selling-Bin/tree/main/src/main/java/com/wdiscute/sellingbin/processors

### Durability Processor

Scales the value of the item based on the remaining durability

```
{
  "values": {
    "minecraft:stone_axe": {
      "base_value": 200,
      "processors": [
        {
          "type": "selling_bin:durability_processor"
        }
      ]
    }
  }
}
```

### Food Value Processor

Adds to the value the item's `nutrition + saturation * 2`. Useful for tags such as c#foods, so customizing every single value manually is not needed.
```
{
  "values": {
    "minecraft:apple": {
      "base_value": 10,
      "processors": [
        {
          "type": "selling_bin:food_processor"
        }
      ]
    }
  }
}
```


### Enchantments Processor

Adds to the value based on the enchantments of the item. Works for both enchanted books and enchanted items.
```
{
  "values": {
    "minecraft:enchanted_book": {
      "base_value": 50,
      "processors": [
        {
          "type": "selling_bin:enchantments_processor",
          "enchantments": {
            "minecraft:aqua_affinity": 40,
            "minecraft:bane_of_arthropods": 20
          }
        }
      ]
    }
  }
}
```


### Quality Food Compatiblity Processor

Adds to the value based on the quality of the item (1.25 means it adds 25% of the base value to the value). This processor only works if the [Quality Food](https://www.curseforge.com/minecraft/mc-mods/quality-food) mod is installed

```
{
  "values": {
    "minecraft:carrot": {
      "base_value": 10,
      "processors": [
        {
          "type": "selling_bin:quality_foods_processor",
          "quality_type": {
            "quality_food:diamond": 2.0,
            "quality_food:gold": 1.5,
            "quality_food:iron": 1.25
          }
        }
      ]
    }
  }
}
```

### Wine Age Processor

Adds to the value based on the age of the wine (1.25 means it adds 25% of the base value to the value). This processor only works if the [[Let's Do] Vinery](https://www.curseforge.com/minecraft/mc-mods/lets-do-vinery) mod is installed

```
{
  "values": {
    "#vinery:red_wine": {
      "base_value": 200,
      "processors": [
        {
          "type": "selling_bin:wine_age_processor",
          "age_multipliers": {
            "1": 1.5,
            "2": 3.0,
            "3": 5.0
          }
        }
      ]
    },
    "#vinery:white_wine": {
      "base_value": 200,
      "processors": [
        {
          "type": "selling_bin:wine_age_processor",
          "age_multipliers": {
            "1": 1.5,
            "2": 3.0,
            "3": 5.0
          }
        }
      ]
    }
  }
}
```

### Beer Quality Processor

Adds to the value based on the quality of the beer (1.25 means it adds 25% of the base value to the value). This processor only works if the [[Let's Do] Brewery](https://www.curseforge.com/minecraft/mc-mods/lets-do-brewery) mod is installed

```
{
  "values": {
    "#brewery:beer": {
      "base_value": 200,
      "processors": [
        {
          "type": "selling_bin:beer_quality_processor",
          "quality_multipliers": {
            "1": 1.5,
            "2": 3.0,
            "3": 5.0
          }
        }
      ]
    }
  }
}
```

# Making Your Own Processor
Making your own processor requires decent Java & Mod development knowledge. I will be happy to code the processor for you if it's for specific mod-compatibility (such as Quality Foods). Reach out to me on discord if there's a processor you'd like to see added!

If that warning doesnt stop you, processors are registry based which extend from `AbstractProcessor`.

You register one just like any other registry in Minecraft. The built-in examples can be found here. https://github.com/wdiscute/Selling-Bin/blob/main/src/main/java/com/wdiscute/sellingbin/processors/ModProcessors.java

It goes without saying you'll need `wd's Selling Bin` as a dependency for your mod. You can use the Curseforge or Modrinth maven as usual. Documentation for that is in the respective website.