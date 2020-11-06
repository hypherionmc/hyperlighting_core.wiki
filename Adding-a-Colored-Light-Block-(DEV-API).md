## Adding a Colored Lighting Block

Adding a block that produces colored lighting is really easy.

You can register the blocks in a dedicated class file ColoredLightRegistrationHandler or from within your block constructors. The guide below contains an example for both.


### Using a dedicated class

Create a file inside your mod that you can call anything you want. 

Add something similar to the code below:

```java
package my.package.name;

import blah.blah.blah;

public class ColoredLightRegistrationHandler {

   public static void initRegistries() {

        // Colored Light Blocks
        if (ModList.get().isLoaded("hypcore")) {
            ColoredLightManager.registerProvider(RegistryHandler.BLOCK_NAME.get(), RegistryHandler.BLOCK_NAME.get()::yourColoredLightEventName);
        }
   }
}
```

So explanation of the code. `RegistryHandler.BLOCK_NAME.get()` gets the actual block class from your Registry handler. `RegistryHandler.BLOCK_NAME.get()::yourColoredLightEvent` refers to the actual method inside your block class that handles the colored lighting. Remember to call `initRegistries()` after your mod has been setup. Please note that this code is CLIENT SIDE ONLY!


To register the block from inside the constructor, your code will look something like this:

```java
package my.package.name;

import blah.blah.blah;

public class MyBlock extends Block {

   public MyBlock(Properties prop) {

        // Colored Light Blocks
        if (ModList.get().isLoaded("hypcore")) {
            ColoredLightManager.registerProvider(this, this::yourColoredLightEventName);
        }
   }
}
```

Your Colored Light method will look something like this:

```java

public Light yourColoredLightEvent(BlockPos pos, BlockState state) {
   return Light.builder().pos(pos).color(1.0f, 0f, 0f, 1.0f).radius(14).build();
}
```

The code above produces a Red Light with a radius of 14 (similar to the light reach of a torch). Your method can be called anything, as long as it is passed correctly to the registration code. WARNING: DO NOT MAKE THIS METHOD STATIC! 

You can also emit colored light based on the value of a block state. For example:

```java
    public Light produceColoredLight(BlockPos pos, BlockState state) {
        if (state.get(LIT)) {
            return Light.builder().pos(pos).color(1.0f, 0f, 0f, 1.0f).radius(14).build();
        } else {
            return null;
        }
    }
```

This will only produce light when the value of LIT is true.

And that's it! It's as simple as that. Keep in mind that this mod is designed in such a way that it is optional, which mean, people can still use your mod without HLC installed.
