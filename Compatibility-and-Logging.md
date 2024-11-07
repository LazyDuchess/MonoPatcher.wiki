# Checking in-game

The `monopatcher` cheat will let you see some Mono Patcher information in-game.

![image](https://github.com/user-attachments/assets/902f4c35-a489-4690-80aa-91e4d10516d9)

![image](https://github.com/user-attachments/assets/aeccdfea-e761-4aed-99fe-03fbbad1d69e)

The version is pretty self-explanatory. As for Initialization Type, it can either be "XML" or "CPP". CPP means the .asi portion of Mono Patcher is installed and running, therefore the library was instantiated very early and in theory more methods could be patched.

XML means Mono Patcher was instantiated through a fallback. This happens a bit later and not as many methods might be reachable.

Ideally you will want this to be CPP, as some replacements and future features might only be possible with the .asi in place.

# Checking logs

The `monopatcher_log` cheat will give you a summary of what methods were replaced.

![image](https://github.com/user-attachments/assets/7c5f65d9-c20c-4a8e-bca3-22169dc65a6b)

# Checking in-script

These values are both accessible from the C# library.

```c#
private void CheckCompatibility()
{
    if (MonoPatcher.Version.CompareTo("1.0.0") == Version.CompareResult.Lower)
    {
        SimpleMessageDialog.Show("Error", $"Your version of Mono Patcher is too old! 1.0.0 is required, you're currently on {MonoPatcher.Version}. Please update.");
    }

    if (MonoPatcher.InitializationType != MonoPatcher.InitializationTypes.CPP)
    {
        SimpleMessageDialog.Show("Error", $"Mono Patcher's .asi component isn't loaded and thus this mod will not work fully.");
    }
}
```