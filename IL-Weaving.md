> [!IMPORTANT]  
> This feature depends on having the ASI installed.

Mono Patcher also allows you to replace methods using IL (Intermediate Language). Although this is a lot more advanced - most of the time you might be better off with a simple replacement.

Unlike replacements, these modifications can stack on top of eachother, although they are harder to write as you need to know about the C# bytecode. They're also a bit more limited than replacements, as custom metadata like strings or type references can't be added to methods.

A list of IL instructions can be found at [Wikipedia](https://en.wikipedia.org/wiki/List_of_CIL_instructions).

For this example, we'll be looking at the `GetDefaultBodyType()` method from the `OnlineDatingProfile` class, which looks like this:

```c#
private DatingBodyTypes GetDefaultBodyType()
{
    if (this.mSimDescription.Weight > 0f)
    {
        return DatingBodyTypes.MoreToLove;
    }
    if (this.mSimDescription.Fitness > 0.5f)
    {
        return DatingBodyTypes.Athletic;
    }
    return DatingBodyTypes.Slim;
}
```

Our goal is to increase the weight threshold for when the method returns `DatingBodyTypes.MoreToLove` to 0.5f, from 0.0f.

In your disassembly program there probably is a feature to view the method in its IL form. In dnSpy you can simply right click anywhere on the method -> Edit IL Instructions...

![image](https://github.com/user-attachments/assets/2b29aae0-6653-4f67-a233-ab6c23d668e5)

This is what the IL for this method looks like:

![image](https://github.com/user-attachments/assets/7a20ac8b-75a2-41ad-b2a3-f72143597b2e)

This is the important part - `ldc.r4` is the IL instruction for loading a float. We can see here that it's loading the 0 float that we want to override

![image](https://github.com/user-attachments/assets/9c20217b-1252-455b-9c39-d044b548e012)

With this in mind, in our script we will search for the `ldc.r4` operand (0x22), with four 0x0 bytes following it for the 0.0 float, and replace it with 0.5

```c#
private void Patch_GetDefaultBodyType()
{
    // Can only do IL weaving if the ASI is loaded.
    if (MonoPatcher.InitializationType != MonoPatcher.InitializationTypes.CPP) return;

    var GetDefaultBodyTypeMethod = typeof(OnlineDatingProfile).GetMethod(nameof(OnlineDatingProfile.GetDefaultBodyType), BindingFlags.NonPublic | BindingFlags.Instance);
    
    // Get the bytecode from the method
    var il = MonoPatcher.GetIL(GetDefaultBodyTypeMethod);

    // Look for the instruction that loads a 0.0 float

    var search = new byte[5];
    // ldc.r4
    search[0] = 0x22;
    // float 0
    search[1] = 0x0;
    search[1] = 0x0;
    search[1] = 0x0;
    search[1] = 0x0;

    var weightLocation = Utility.FindInByteArray(il, search);

    if (weightLocation == -1) return;

    // Replace the 0.0 float with 0.5
    Array.Copy(BitConverter.GetBytes(0.5f), 0, il, weightLocation+1, 4);

    // Patch the method
    MonoPatcher.ReplaceIL(GetDefaultBodyTypeMethod, il);
}
```