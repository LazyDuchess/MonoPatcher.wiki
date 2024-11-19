> [!IMPORTANT]  
> This feature depends on having the ASI installed.

This is a very rare case, but sometimes you might want to replace a method that's run way too early for it to be replaced - or for whatever reason, you might want to replace a method at runtime when it's potentially already been ran.

By default this won't work and the method will behave the same as it's already been compiled. However, you can manually force recompilation of methods in such cases:

```c#
private void ReplaceSpawnClothingPileMethod()
{
    var spawnClothingPileMethodOriginal = ReflectionUtility.GetMethod(nameof(Sim.SpawnClothingPileOneShot), typeof(Sim));
    var spawnClothingPileMethodReplacement = ReflectionUtility.GetMethod(nameof(SpawnClothingPileOneShot_Replacement), typeof(SimPatch));

    MonoPatcher.ReplaceMethod(spawnClothingPileMethodOriginal, spawnClothingPileMethodReplacement);

    using (new ForceRecompilation())
    {
        PlumbBob.SelectedActor.SpawnClothingPileOneShot();
    }
}

// Don't spawn clothing piles.
public void SpawnClothingPileOneShot_Replacement()
{
    // Recompiling - don't do anything.
    if (ForceRecompilation.Active) return;
    SimpleMessageDialog.Show("Mono Patcher", "Tried to spawn clothing pile");
}
```

They key is here:
```c#
using (new ForceRecompilation())
{
    PlumbBob.SelectedActor.SpawnClothingPileOneShot();
}
```

Any method calls you wrap inside a `using (new ForceRecompilation())` block will be forcefully re-compiled and executed.

Since we simply want the method to be recompiled and not executed, we can check if we're recompiling and exit out early - therefore not doing anything if we are, by checking the `ForceRecompilation.Active` variable in the replacement method:

```c#
// Don't spawn clothing piles.
public void SpawnClothingPileOneShot_Replacement()
{
    // Recompiling - don't do anything.
    if (ForceRecompilation.Active) return;
    SimpleMessageDialog.Show("Mono Patcher", "Tried to spawn clothing pile");
}
```