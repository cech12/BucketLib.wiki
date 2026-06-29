# Add a Bucket


## Adding BucketLib to your project:

[![](https://jitpack.io/v/cech12/BucketLib.svg)](https://jitpack.io/#cech12/BucketLib)

Add the following to your `build.gradle` file:

```groovy
repositories {
    maven {
      name 'Jitpack'
      url 'https://jitpack.io'
    }
}
```

Neoforge:
```groovy
dependencies {
    implementation "com.github.cech12.BucketLib:neoforge:${bucketlib_version}"
}
```

Forge:
```groovy
dependencies {
    implementation "com.github.cech12.BucketLib:forge:${bucketlib_version}"
}
```

Fabric:
```groovy
dependencies {
    //required dependency by bucketlib
    modImplementation("me.shedaniel.cloth:cloth-config-fabric:${cloth_config_version}") {
        exclude(group: "net.fabricmc.fabric-api")
    }
    modImplementation("com.github.cech12.BucketLib:fabric:${bucketlib_version}")
}
```

Replace `${bucketlib_version}` with the version of BucketLib that you want to use. The actual versions can be found [here](https://jitpack.io/api/builds/com.github.cech12/BucketLib) or on the Github Releases page. If you are planning to support a version range, please consider my [versioning description](https://gist.github.com/cech12/69319028e88c50349a6b044000a6607b) to choose the right range.

Forge specific: BucketLib adds mixins and developers need to make sure to tweak their run configurations in order to launch the game in their development environment.
Add both of these lines to the `configureEach {}` run configuration block in the `build.gradle` (or to both the `client {}` and `server {}`). These can be placed anywhere within the run configuration, the order does not matter. (**not required for versions before BucketLib 1.19.3-1.2.0.0**)

```groovy
property 'mixin.env.remapRefMap', 'true'
property 'mixin.env.refMapRemappingFile', "${buildDir}/createSrgToMcp/output.srg"
```

Don't forget to re-generate your IDE runs. (`genIntellijRuns`, `genEclipseRuns`, or `genVSCodeRuns`)

### Before BucketLib 1.20.6-3.3.0.0 (Forge)

In 1.20.6 Forge removed the obfuscation. So, before that version, the `build.gradle` adjustments were differently:

```groovy
dependencies {
    implementation fg.deobf("com.github.cech12.BucketLib:forge:${bucketlib_version}")
}
```

### Before BucketLib 1.20.2-3.0.0.0

The `build.gradle` adjustments were differently:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly fg.deobf("com.github.cech12:BucketLib:${bucketlib_version}:api")
    runtimeOnly fg.deobf("com.github.cech12:BucketLib:${bucketlib_version}")
}
```

All other adjustments are the same. (see above)

## Create your bucket

To create a bucket, you only need to register a new item of the class `UniversalBucketItem` and register it via an IMC message at the BucketLib mod by using the `BucketLibApi::registerBucket` method.

Here is an example of a Forge mod:

```java
//...
import de.cech12.bucketlib.api.BucketLibApi;
import de.cech12.bucketlib.api.item.UniversalBucketItem;
//...

@Mod(MOD_ID)
public class YourMod {

    public static final String MOD_ID = "yourmod";
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, MOD_ID);

    public static final RegistryObject<Item> YOUR_BUCKET = ITEMS.register("your_bucket", () -> new UniversalBucketItem(
        //configure your bucket by changing the properties (this example sets the durability of the bucket to 100)
        new UniversalBucketItem.Properties().durability(100)
    ));

    public YourMod() {
        IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();
        //example of registering your bucket item
        ITEMS.register(modEventBus);
        //register for IMC event (can also be done by using "@SubscribeEvent")
        modEventBus.addListener(this::sendImc);
    }

    private void sendImc(InterModEnqueueEvent evt) {
        //register your bucket at the BucketLib mod to activate all features for your bucket
        BucketLibApi.registerBucket(YOUR_BUCKET.getId());
    }

}
```

## Configure your bucket

Your bucket can be configured by changing the passed `UniversalBucketItem.Properties` object.

Here is an example of the [Ceramic Bucket](https://github.com/cech12/CeramicBucket) Forge mod (a NeoForge version can also be found there):

```java
    public static final RegistryObject<Item> CERAMIC_BUCKET = ITEMS.register("ceramic_bucket", () -> new UniversalBucketItem(
            new UniversalBucketItem.Properties()
                    .upperCrackingTemperature(ServerConfig.CERAMIC_BUCKET_BREAK_TEMPERATURE)
                    .crackingFluids(ModTags.Fluids.CERAMIC_CRACKING)
                    .milking(ServerConfig.MILKING_ENABLED)
                    .entityObtaining(ServerConfig.FISH_OBTAINING_ENABLED)
                    .dyeable(14975336) //dyeable was removed in 1.21.4-4.3.0.0 in favor of defining tints in the model files
                    .durability(ServerConfig.CERAMIC_BUCKET_DURABILITY)
    ));
```

It adds server config objects to the properties `upperCrackingTemperature`, `entityObtaining`, `milking` and `durability` to let the users decide the values.
The property `crackingFluids` can be set via a list of fluids or (in this case) with a fluid tag. This enables the possibility to change the fluids with datapacks or mods like CraftTweaker.
The property `dyeable` contains a hard coded color and enables the possibility to dye the bucket.

A list of all properties can be found in the class [`UniversalBucketItem.Properties`](https://github.com/cech12/BucketLib/blob/1.20/common/src/main/java/de/cech12/bucketlib/api/item/UniversalBucketItem.java).

### Since 26.1

The vanilla dye recipe changed and you need to add your own recipe to enable dyeing at the crafting table:

Example:
```
{
  "type": "minecraft:crafting_dye",
  "category": "misc",
  "dye": "#minecraft:dyes",
  "result": {
    "id": "ceramicbucket:ceramic_bucket"
  },
  "target": "ceramicbucket:ceramic_bucket"
}
```

### Since 1.21.4

The `dyeable` method was removed in favor of defining tints in the model files, to not hardcode the colors any longer.

### Since 1.20.6

Handling enchantment and dyeable behaviour were moved to item tags in vanilla Minecraft. Therefore it is recommended to add your bucket to the following item tags:

- `minecraft:dyeable` when you configured your custom bucket with the `dyeable` method. (enables the dye recipe)
- `minecraft:enchantable/durability` when you configured your custom bucket with the `durability` method. (enables the unbreaking enchantment)

## Models & Textures

### since 1.21.4-4.3.0.0

To have a dynamic item model for your new bucket, you should use the given model type `bucketlib:universal_bucket` wihtin your item model (assets/YOURMOD/items/your_bucket.json). It automatically adds the content textures (fluids, blocks, entities) and provides standard textures for the `base`, `lowerBase`, `fluidMask`, `crackedBase`, `crackedLowerBase`, `crackedFluidMask`.

The `lower` textures are needed for entity buckets, because the textures of them are placed lower than for fluid or block buckets. Example textures can be found [here](https://github.com/cech12/BucketLib/tree/1.20/common/src/main/resources/assets/bucketlib/textures/item) and in the [Ceramic Bucket mod](https://github.com/cech12/CeramicBucket/tree/1.20/common/src/main/resources/assets/ceramicbucket/textures/item).

The cracked textures only need to be overridden if your bucket uses cracking properties like `upperCrackingTemperature ` or `lowerCrackingTemperature`.

You can add a tint color, if your bucket is dyeable. Don't forget to add your bucket to the "minecraft:dyeable" item tag, if you want it to be dyeable using dye at the crafting table.

It is recommended to not overwrite the fluid masks and to have a similar position for the bucket contents to support the textures of other mods entities & blocks, that can be picked up by a bucket.

Here is an example of the [Ceramic Bucket](https://github.com/cech12/CeramicBucket) mod:

```json
{
  "model": {
    "type": "bucketlib:universal_bucket",
    "textures": {
      "base": "ceramicbucket:item/ceramic_bucket",
      "lowerBase": "ceramicbucket:item/ceramic_bucket_lower",
      "crackedBase": "ceramicbucket:item/ceramic_bucket_cracked",
      "crackedLowerBase": "ceramicbucket:item/ceramic_bucket_cracked_lower"
    },
    "tints": [
      {
        "type": "minecraft:dye",
        "default": -1801880
      }
    ]
  }
}
```

### before 1.21.4-4.3.0.0

To have a dynamic item model for your new bucket, you should use the given parent model [`bucketlib:item/universal_bucket`](https://github.com/cech12/BucketLib/blob/1.20/forge/src/main/resources/assets/bucketlib/models/item/universal_bucket.json) wihtin your item model (assets/YOURMOD/models/item/your_bucket.json). It automatically adds the content textures (fluids, blocks, entities) and provides standard textures for the `base`, `lowerBase`, `fluidMask`, `crackedBase`, `crackedLowerBase`, `crackedFluidMask`.

You can overwrite the standard textures to add your own design to your bucket.

The `lower` textures are needed for entity buckets, because the textures of them are placed lower than for fluid or block buckets. Example textures can be found [here](https://github.com/cech12/BucketLib/tree/1.20/common/src/main/resources/assets/bucketlib/textures/item) and in the [Ceramic Bucket mod](https://github.com/cech12/CeramicBucket/tree/1.20/common/src/main/resources/assets/ceramicbucket/textures/item).

The cracked textures only need to be overridden if your bucket uses cracking properties like `upperCrackingTemperature ` or `lowerCrackingTemperature`.

It is recommended to not overwrite the fluid masks and to have a similar position for the bucket contents to support the textures of other mods entities & blocks, that can be picked up by a bucket.

Here is an example of the [Ceramic Bucket](https://github.com/cech12/CeramicBucket) mod:

```json
{
  "parent": "bucketlib:item/universal_bucket",
  "textures": {
    "base": "ceramicbucket:item/ceramic_bucket",
    "lowerBase": "ceramicbucket:item/ceramic_bucket_lower",
    "crackedBase": "ceramicbucket:item/ceramic_bucket_cracked",
    "crackedLowerBase": "ceramicbucket:item/ceramic_bucket_cracked_lower"
  }
}
```

## Example Mods
* Ceramic Bucket ([Github](https://github.com/cech12/CeramicBucket), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/ceramic-bucket), [Modrinth](https://modrinth.com/mod/ceramic-bucket))
* More Buckets ([Github](https://github.com/R4mBLeR/MoreBuckets), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/morebuckets), [Modrinth](https://modrinth.com/mod/morebuckets))
* SimpleOres (Copper Bucket) ([Github](https://github.com/Sinhika/SimpleOres2), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/simpleores), [Modrinth](https://modrinth.com/mod/simpleores))
* SimpleOres Fabric (Copper Bucket) ([Github](https://github.com/Paulem79/SimpleOres-fabric), [Curseforge](https://legacy.curseforge.com/minecraft/mc-mods/simpleores-fabric), [Modrinth](https://modrinth.com/mod/simpleores-fabric))
* Wooden Bucket ([Github](https://github.com/cech12/WoodenBucket), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/wooden-bucket), [Modrinth](https://modrinth.com/mod/wooden-bucket))

# Make your mod compatible

## Classes & interfaces

### Fluids

Every **registered** fluid that returns through its `getBucket()` method a bucket item which extends the `BucketItem` class is compatible with this library mod.

### Blocks

Your mod adds bucket items which contain blocks (like powder snow)?
To be compatible with this library mod, these bucket items need to extend the vanilla `SolidBucketItem` class.

### Entities

When your mod adds entities that can be picked up with a bucket, some things must be followed to be compatible with this library mod.

The bucket items must extend the vanilla class `MobBucketItem` and the corresponding entities must implement the vanilla interface `Bucketable`.

## Textures

The textures of your bucket contents (blocks & entities) must be placed in the following directory:

`assets/YOURMOD/textures/item/bucket_content/ID_OF_CONTENT.png`

**Example:** Your mod with the mod id `epicmod` adds a new block with the id `epicmod:quicksand`. Your texture should be placed here: ``assets/epicmod/textures/item/bucket_content/quicksand.png``

Since 1.20.1-2.3.6.0, 1.20.4-3.2.3.0, 1.20.6-3.3.2.0, 1.21-4.1.3.0 and 1.21.3-4.2.1.0 you can also oversteer the fluid textures in the same way like for entities and blocks.

**Example:** You don't want to use the animated texture of your "bestmod:special_lava" fluid, then place an overlay texture to that place in your resource pack: ``assets/bestmod/textures/item/bucket_content/special_lava.png``

## Example Mods
* [Alex's Mobs](https://github.com/Alex-the-666/AlexsMobs) ([PR](https://github.com/Alex-the-666/AlexsMobs/pull/955)) supported since [alexsmobs-1.18.1](https://www.curseforge.com/minecraft/mc-mods/alexs-mobs/files/3782294)
* [Aquaculture 2](https://github.com/TeamMetallurgy/Aquaculture) ([PR](https://github.com/TeamMetallurgy/Aquaculture/pull/336)) supported since [Aquaculture-1.18.2-2.3.7](https://www.curseforge.com/minecraft/mc-mods/aquaculture/files/3844973)
* [Better Animals Plus](https://github.com/itsmeow/betteranimalsplus) ([PR](https://github.com/itsmeow/betteranimalsplus/pull/348)) supported since [Better Animal Plus 11.0.8](https://www.curseforge.com/minecraft/mc-mods/betteranimalsplus/files/4239041)
* [Fins and Trails](https://github.com/teamdraco/finsandtails) ([1.18 PR](https://github.com/teamfusion/finsandtails/pull/15) and [1.19 PR](https://github.com/teamfusion/finsandtails/pull/26) merged) supported since [finsandtails-1.20.1-1.1.0](https://www.curseforge.com/minecraft/mc-mods/fins-and-tails/files)
* [Naturalist](https://github.com/starfish-studios/Naturalist) ([1.18 PR](https://github.com/starfish-studios/Naturalist/pull/9),  [1.19 PR](https://github.com/starfish-studios/Naturalist/pull/48), [1.21 PR](https://github.com/crispytwig/Naturalist/pull/98)) supported since [Naturalist 3.0.3](https://www.curseforge.com/minecraft/mc-mods/naturalist/files/4544557)
* [Quicksand](https://github.com/Moodsss/Quicksand) ([PR](https://github.com/Moodsss/Quicksand/pull/3/files)) supported since [quicksandPR-1.5-HF](https://www.curseforge.com/minecraft/mc-mods/quick_sand/files/3662055)
* [The Undergarden](https://github.com/quek04/The-Undergarden) ([1.18 PR](https://github.com/quek04/The-Undergarden/pull/142) and [1.19 PR](https://github.com/quek04/The-Undergarden/pull/155) rejected by creator)
* [Unusual Fish](https://github.com/Peeko32213/UnusualFish) ([PR](https://github.com/Peeko32213/UnusualFish/pull/15)) partially supported since [Unusual Fish 1.0.0](https://www.curseforge.com/minecraft/mc-mods/unusual-fish/files/3823222)
* [Unusual Prehistory](https://github.com/Peeko32213/Unusual-Prehistory) ([PR](https://github.com/Peeko32213/Unusual-Prehistory/pull/3)) supported since [Unusual Prehistory 1.3.3](https://www.curseforge.com/minecraft/mc-mods/unusual-prehistory-forge/files/4533673)
* [Upgrade Aquatic](https://github.com/team-abnormals/upgrade-aquatic) ([PR](https://github.com/team-abnormals/upgrade-aquatic/pull/361) rejected by creators)
