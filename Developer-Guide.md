# Add a Bucket

## Adding BucketLib to your project:

[![](https://jitpack.io/v/cech12/bucketlib.svg)](https://jitpack.io/#cech12/bucketlib)

Add the following to your `build.gradle` file:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly fg.deobf("com.github.cech12:bucketlib:${project.bucketlib_version}:api")
    runtimeOnly fg.deobf("com.github.cech12:bucketlib:${project.bucketlib_version}")
}
```

Replace `${project.bucketlib_version}` with the version of BucketLib that you want to use. The actual versions can be found on the [Github release page](https://github.com/cech12/BucketLib/releases).

## Create your bucket

To create a bucket, you only need to register a new item of the class `UniversalBucketItem` and register it via an IMC message at the BucketLib mod by using the `BucketLibApi::registerBucket` method.

Here is an example:

```java
//...
import cech12.bucketlib.api.BucketLibApi;
import cech12.bucketlib.api.item.UniversalBucketItem;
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

Here is an example of the [Ceramic Bucket](https://github.com/cech12/CeramicBucket) mod:

```java
    public static final RegistryObject<Item> CERAMIC_BUCKET = ITEMS.register("ceramic_bucket", () -> new UniversalBucketItem(
            new UniversalBucketItem.Properties()
                    .upperCrackingTemperature(ServerConfig.CERAMIC_BUCKET_BREAK_TEMPERATURE)
                    .crackingFluids(ModTags.Fluids.CERAMIC_CRACKING)
                    .milking(ServerConfig.MILKING_ENABLED)
                    .entityObtaining(ServerConfig.FISH_OBTAINING_ENABLED)
                    .dyeable(14975336)
                    .durability(ServerConfig.CERAMIC_BUCKET_DURABILITY)
    ));
```

It adds server config objects to the properties `upperCrackingTemperature`, `entityObtaining`, `milking` and `durability` to let the users decide the values.
The property `crackingFluids` can be set via a list of fluids or (in this case) with a fluid tag. This enables the possibility to change the fluids with datapacks or mods like CraftTweaker.
The property `dyeable` contains a hard coded color and enables the possibility to dye the bucket.

A list of all properties can be found in the class [`UniversalBucketItem.Properties`](https://github.com/cech12/BucketLib/blob/1.18/src/main/java/cech12/bucketlib/api/item/UniversalBucketItem.java).

# Make your mod compatible

TODO