This guide is going to assume that you're familiar with [Sims 3 Script Modding](https://modthesims.info/wiki.php?title=Tutorial:Sims_3_Pure_Scripting_Modding) already, so it won't walk you through creating a C# project and extracting and referencing Sims 3 libraries.

# Setting up the Visual Studio project

To being development, you should clone this repository by using a Git tool or just [downloading the source code as a zip](https://github.com/LazyDuchess/MonoPatcher/archive/refs/heads/main.zip).

Assuming you're using Visual Studio, once you have your Script Mod project created you should head to the Solution Explorer -> right click on your solution -> Add -> Existing Project, and head to where the `MonoPatcher.csproj` is. This is located under the `MonoPatcher` subdirectory in the repository.

![image](https://github.com/user-attachments/assets/29986eb5-be9f-4952-bdf2-7fb65d712fb6)

![image](https://github.com/user-attachments/assets/31b17bdd-2dcb-45d6-915d-64829de1d229)

After this, you will have access to the MonoPatcher project in your solution. Make sure you also add a Reference to it in your mod's project.

![image](https://github.com/user-attachments/assets/efd9faed-ce4d-4b72-9be4-4a10bf008ec6)

![image](https://github.com/user-attachments/assets/198df077-a361-47a4-af2d-1ab7507d13a3)

![image](https://github.com/user-attachments/assets/54ea33e8-33f1-4001-a061-bd13c78803c6)

# Plugin boilerplate

You can then create a `Main` class for your mod like so:

```c#
using MonoPatcherLib;

namespace SamplePatches
{
    [Plugin]
    public class Main
    {

    }
}
```

The `[Plugin]` attribute tells MonoPatcher to create this class as soon as possible and apply all of the replacements present in the mod's assembly.

Alternatively, you can manually apply your method replacements like so:

```c#
using MonoPatcherLib;

namespace SamplePatches
{
    [Plugin(false)]
    public class Main
    {
        public Main()
        {
            // Apply all patches
            MonoPatcher.PatchAll();
        }
    }
}
```

Here you manually apply patches in your class constructor which is called on initialization. Note the (false) in the Plugin attribute - this lets MonoPatcher know that you don't want your replacements applied automatically. This can be useful if you don't want to apply your patches if a certain condition isn't met (Think mod or game version incompatibilities)

Since the mod instantiation is handled by MonoPatcher, you do not need to create a Tuning XML and Tunable instantiator field as you would have to with normal script mods.

Now that you're done setting up, you can begin coding! You might want to take a look at the [SamplePatches](https://github.com/LazyDuchess/MonoPatcher/tree/main/Samples/SamplePatches) project included in the repository, as it includes example code on how to replace methods.

Move to [Replacing Code](https://github.com/LazyDuchess/MonoPatcher/wiki/Replacing-Code) to learn how to start replacing methods in your script.