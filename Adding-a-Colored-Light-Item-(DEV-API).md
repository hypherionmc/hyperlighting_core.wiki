## Adding a Colored Lighting Item

Adding an item that produces colored lighting is really easy.

Add the following to the top of your Item Class file:

`@ColoredLightItem`.

So for example, your class will look like this:

```java
package my.package.name;

import blah.blah.blah;

@ColoredLightItem
public class MyColoredLightItem extends Item {


}
```

Now add a method similar to the following to your class:

```java
@ColoredLightEvent
@ColoredLightEvent
    public Light produceLight(Entity entity) {
        return Light.builder().pos(APIUtils.entityPos(entity)).color(1.0f, 1.0f, 1.0f, 1.0f).radius(14).build();
    }
```

The code above produces a white Light with a radius of 14 (similar to the light reach of a torch). Your method can be called anything, as long as it contains the `@ColoredLightEvent` annotation. (APIUtils is part of the HLC API Package)


And that's it! It's as simple as that. Keep in mind that this mod is designed in such a way that it is optional, which mean, people can still use your mod without HLC installed.
