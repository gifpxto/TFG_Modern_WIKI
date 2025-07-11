## Cheat Sheet
The purpose of this page is for developers to document helpful functions for future use. If you have any JavaScript or java code that would be nice to share please put it here.

***
# JavaScript:
## Tag to array
Here is an example of turning an item tag into an array, you can omit any part as necessary.
```js
	const tag_array = Ingredient.of('#forge:tag').itemIds.toArray().map(String);
```
* .itemIds
This accesses the list of item ids from that ingredient tag. The result is a Java Set.
* .toArray()
This converts the list (which is a Java Set) into a JavaScript array.
* .map(String)
This converts each item ID in the array to a string. Required for most js functions, but not all.

## Tag Subtraction
Here is an example of using an array in a recipe to produce the same array, except the original item. Useful for stonecutters, dyeing, etc.
```js
	const tag_array = Ingredient.of('#forge:tag').itemIds.toArray().map(String);

	tag_array.forEach(item => {
		event.stonecutting(item, 
			Ingredient.of('#forge:tag').subtract(item)
		).id(`tfg:stonecutter/${item.replace(/:/g, "/")}`)
	})
```
## JavaScript to JSON
The example below is used in the armor trim builder.
```js
materials.forEach(material => {
    const trimfilepaths = [
      `kubejs/data/minecraft/trim_material/${material.materialName}.json`,
      `kubejs/data/tfc/trim_material/${material.materialName}.json`
    ];
  
    const newtrimdata = {
      asset_name: material.materialName,
      description: {
        color: material.nameColor,
        translate: `trim_material.tfc.${material.materialName}`
      },
      ingredient: material.itemName,
      item_model_index: material.indexNumber
    };
  
    trimfilepaths.forEach(trimfilepaths => {
      const existingData = JsonIO.read(trimfilepaths);
  
      // Only write if the file is missing or contents are different
      if (JSON.stringify(existingData) !== JSON.stringify(newtrimdata)) {
        JsonIO.write(trimfilepaths, newtrimdata);
      }
    });
  });
```
1. Declare the file paths. (example above: `trimfilepaths`)
2. Create a const version of the json information. (example above: `newtrimdata`)
3. For each file path, read its contents, and write new data if missing. (example above: existingData)

## Using Fluid Tags
If you want to use a fluid tag in a gregtech recipe; use the example below. Instead of `Fluid.of()`
```js
    JsonIO.of({ amount: int, value: { tag: "forge:fluid_tag" }})
```
(this is fixed in GT 7!)

***
# Java:
## Extra Mixins
[Extra Mixins](https://github.com/LlamaLad7/MixinExtras/wiki)

If your mixin overrides anything in minecraft or injects into a method that was inherited from something in minecraft, your mixin needs `remap = true`. Everything else should use `remap = false`.

To get a mixin's remap path, right-click the method in intellij and hit Copy Special > Mixin Target Reference

***

# JSON:

***

# Greate:
## Prevent Auto Generation
[Documentation](https://github.com/GreateBeyondTheHorizon/Greate/wiki)

If you want to generate a recipe for a gregtech machine _without_ greate generating a recipe (for example, a bender recipe that you don't want in the mech press), put `_electric_only` or `_manual_only` on the end of the recipe ID.
(`_manual_only` is inspired by base create, where this suffix stops create from generating a bulk blasting recipe from a smelting recipe, etc)

# Firmalife
You can grow planters instantly by right-clicking them with a block of bedrock.

# GregTech
## Custom Chemical Formulas
If you've got a custom material with a more complex chemical formula, but you need to tell gregtech "it's composed of X oxygen, Y hydrogen, Z whatever" for it to generate decomp recipes, you can use:
```js
    material.setFormula("Al2Si2O5(OH)4", true)
```
to change the chemical formula tooltip to whatever you'd like! I think the `true` turns the numbers into subscripts.

## Balancing Chemical Formulas
The gregtech discord has a bot for checking your chemical formulas are balanced. [Here's](https://discord.com/channels/701354865217110096/1186025944222269580/1392395245248974900) an example.

For solid items, 1 mol = however many atoms are in that molecule of that item, so 1 mol of Al2O3 is 5 sapphire dust.

For liquid items it's the opposite, where 1 mol = 1 bucket. So 1 mol of H2O is one bucket.