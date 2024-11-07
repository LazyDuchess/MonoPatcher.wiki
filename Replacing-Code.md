# Methods
You can replace any method by sticking a [ReplaceMethod] attribute on top of the replacement, like so:
```c#
 // Don't spawn clothing piles.

 [ReplaceMethod(typeof(Sim), "SpawnClothingPileOneShot")]
 public void SpawnClothingPileOneShot_Replacement()
 {

 }
```
The first argument of the ReplaceMethod attribute is the Type containing the method you want to replace. In this case, we're looking to hook into the Sim type. The second argument is the name of the method we wish to replace, in this case SpawnClothingPileOneShot. When you do this, make sure that the arguments and return values match between the original method and your replacement.

# Properties
Properties can be replaced easily in a similar way, by using the ReplaceProperty attribute instead and providing the original property's Type and name.
```c#
// Replaces the getter for Sim full names.
[ReplaceProperty(typeof(SimDescriptionCore), "FullName")]
private string SimFullNamePatch
{
    get
    {
        return "Mono Patcher";
    }
}
```

# Types
TypePatch attributes can be stuck on top of class or struct definitions to have Mono Patcher automatically go through its methods and properties and replace the matching ones from the original class.
```c#
[TypePatch(typeof(Lot))]
public class LotPatch
{
    // Mono Patcher will automatically replace the relevant method in the Lot class.
    public bool IsActorHereOrComingHere(Sim sim)
    {
        return false;
    }
}
```

# Replacing methods manually
If for whatever reason you don't wish to use the [ReplaceMethod] attribute, feel free to use Reflection yourself to retrieve `MethodHandle` instances.

You can then call the `MonoPatcher.ReplaceMethod(MethodInfo originalMethod, MethodInfo replacementMethod)` method to execute the replacement manually.

The Property version of this is `MonoPatcher.ReplaceProperty(PropertyInfo originalProp, PropertyInfo replacementProp)`. You just need to provide `PropertyInfo` instances instead.

Continue to [Working with replaced methods](https://github.com/LazyDuchess/MonoPatcher/wiki/Working-with-replaced-methods) to learn the caveats of replaced methods and how to access instance data.