All filled buckets, that are generated with this mod, can be used as ingredient in data pack recipes.

### Bucket with specific fluid

You can add the filled bucket with a specific fluid as ingredient of a recipe:
```
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "type": "bucketlib:fluid",
      "fluid": "minecraft:water"
    }
  ],
  "result": {
    "item": "minecraft:grass"
  }
}
```
It is important that the `type` is `bucketlib:fluid`. The `fluid` must be an existing fluid.

### Bucket with fluid tag

You can also define a fluid tag instead of a specific fluid:
```
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "type": "bucketlib:fluid",
      "tag": "minecraft:water"
    }
  ],
  "result": {
    "item": "minecraft:grass"
  }
}
```
It is importent that the `type` is `bucketlib:fluid`. The `tag` must be a defined fluid tag.

### Milk bucket

If you need to add a recipe with milk buckets, you should use the ingredient type `bucketlib:milk`, to cover all special cases for milk.

```
{
  "type": "minecraft:crafting_shaped",
  "category": "misc",
  "pattern": [
    "FFF",
    "BEB",
    "CCC"
  ],
  "key": {
    "F": {
      "type": "bucketlib:milk"
    },
    "B": {
      "item": "minecraft:sugar"
    },
    "C": {
      "item": "minecraft:wheat"
    },
    "E": {
      "tag": "forge:eggs"
    }
  },
  "result": {
    "item": "minecraft:cake"
  }
}
```
It is importent that the `type` is `bucketlib:milk`.

### Examples

Here you can find some example recipes, which are already included in this library mod:

https://github.com/cech12/BucketLib/tree/1.20/common/src/main/resources/data/bucketlib/recipes
