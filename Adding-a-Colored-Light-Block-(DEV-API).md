## Adding a Colored Lighting Block

Adding a block that produces colored lighting is really easy.

Add the following to the top of your Block Class file:

`@ColoredLightBlock`.

So for example, your class will look like this:

```java
package my.package.name;

import blah.blah.blah;

@ColoredLightBlock
public class MyColoredLightBlock extends Block {


}
```

Now add a method similar to the following to your class:

```java
@ColoredLightEvent
public Light produceColoredLight(BlockPos pos, BlockState state) {
   return Light.builder().pos(pos).color(1.0f, 0f, 0f, 1.0f).radius(14).build();
}
```

The code above produces a Red Light with a radius of 14 (similar to the light reach of a torch). Your method can be called anything, as long as it contains the `@ColoredLightEvent` annotation.

You can also emit colored light based on the value of a block state. For example:

```java
@ColoredLightEvent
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
