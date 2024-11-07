# Accessing class instance in replaced methods

Say, you have a situation where you want to change the Sim's tooltips so that instead of displaying their full names they only display their first name. For this you would want to replace their `ToTooltipString` method:

```c#
[ReplaceMethod(typeof(Sim), "ToTooltipString")]
public string ToTooltipString()
{
    return "";
}
```

Here we're simply returning an empty string. How do we access the Sim's name if there are no references to it?

There's a simple workaround for this - the following small code snippet will give you the class instance running the replaced method:

```c#
var sim = (Sim)(this as object);
```

So the finished replacement would look something like this:

```c#
[ReplaceMethod(typeof(Sim), "SpawnClothingPileOneShot")]
public string ToTooltipString()
{
    var sim = (Sim)(this as object);

    if (sim == null || sim.SimDescription == null)
        return string.Empty;

    return sim.SimDescription.FirstName;
}
```

# Adding new methods to existing class

Keep in mind that Mono Patcher only replaces existing methods; It can't add new ones to existing classes. The code below will not work:

```c#
 [TypePatch(typeof(Sim))]
 public class SimPatch
 {
     public string ToTooltipString()
     {
         return GetMyFirstName();
     }

     // invalid - new method in class instance.
     public string GetMyFirstName()
     {
         return ((Sim)(this as object)).SimDescription.FirstName;
     }
 }
```

Instead, to emulate this behavior, you will want to create static methods and pass the reference to them.

```c#
[TypePatch(typeof(Sim))]
public class SimPatch
{
    public string ToTooltipString()
    {
        return GetMyFirstName((Sim)(this as object));
    }

    // Good! this method is static and belongs to SimPatch
    public static string GetMyFirstName(Sim sim)
    {
        return sim.SimDescription.FirstName;
    }
}
```