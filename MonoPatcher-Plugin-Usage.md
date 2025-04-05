# MonoPatcher Plugins

## What are they?

MonoPatcher plugins are native DLLs that MonoPatcher will load when the game starts.  
They allow mod authors to extend the functionality of their mods in ways that aren't possible with scripts alone.

> [!CAUTION]
> As MonoPatcher plugins are native DLLs, they are **completely unrestricted** in what they can do to and with your computer.
>
> Only install MonoPatcher plugins from mod authors that you trust.  
> If you would not trust a `.exe` file from a person, do not trust a `.dll` file from that person.

> [!IMPORTANT]
> MonoPatcher plugins will work only if MonoPatcher's `MonoPatcher.asi` file and `wininet.dll` file are present in your game's `Game\Bin` folder.  
> See the next section if you do not know what this means.
>
> This does also mean that MonoPatcher plugins work with only the Windows version of the game. (Sorry, macOS users.)

## How are they installed and used?

MonoPatcher plugins are installed by moving their files into the `Game\Bin\MonoPatcher\plugins` folder within your game's installation folder.  
If no such folder exists, you can create the folder.

All DLL files within the `Game\Bin\MonoPatcher\plugins` folder, and within any folders within that folder (no matter how deeply nested), will be automatically loaded as MonoPatcher plugins.

MonoPatcher itself requires only a single DLL file for a plugin, but the plugins themselves may require extra files, so be sure to follow the installation instructions for the mod providing the plugin.

### Finding your game's installation folder

If you do not know how to find your game's installation folder, please refer to these instructions as per the version of the game that you play.
- [The EA App version](#the-ea-app-version)
- [The Steam version](#the-steam-version)
- [Other versions of the game](#other-versions-of-the-game)

#### The EA App version

1. Open the EA App.
2. Navigate to your games library.
3. Open the page for "The Sims 3".
4. Press the "Manage" button, which is beside the "Play" button.
5. Press the "View properties" option.
6. Press the "OPEN FOLDER" button.
7. The game's installation folder will open up in a new window, and you can proceed to the [Installation Instructions section](#installation-instructions).

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="805" src="https://github.com/user-attachments/assets/63a2d74c-a3b9-4aae-bc94-e32e20bb8cdf" />
<img width="457" src="https://github.com/user-attachments/assets/4d687328-5783-45bf-9666-e657846d78cd" />
</details>

#### The Steam version

1. Open Steam.
2. Navigate to your games library.
3. Right-click on "The Sims 3" in the list of games on the left.
4. Select the "Manage" option.
5. Press the "Browse Local Files" button.
6. The game's installation folder will open up in a new window, and you can proceed to the [Installation Instructions section](#installation-instructions).

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)<br>
(The screenshots are for a different game—I'm not buying The Sims 3 a second time!)
</summary>
<img width="712" src="https://github.com/user-attachments/assets/f7cd0f02-a660-4b57-8122-d79c0aeb2327" />
</details>


#### Other versions of the game

The procedure for this differs slightly depending on where the shortcut that you use to open the game is.  
Please select the option that applies to you:
- [Shortcut on the desktop or in a folder](#shortcut-on-the-desktop-or-in-a-folder)
- [Shortcut pinned in the start menu](#shortcut-pinned-in-the-start-menu)
- [Shortcut in the start menu that isn't pinned](#shortcut-in-the-start-menu-that-isnt-pinned)

##### Shortcut on the desktop or in a folder

1. Right-click on the shortcut that you normally use to open the game.
2. Press the "Open file location" option.
3. The game's installation's `Game\Bin` folder will open up in a new window.
4. Press the "up arrow" button near the top left of the window to go up to the game's `Game` folder.
5. Press the "up arrow" button near the top left of the window to go up to the game's installation folder.
6. You can proceed to the [Installation Instructions section](#installation-instructions).

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="540" src="https://github.com/user-attachments/assets/9a014fad-140d-402d-94b8-17a76b9f11e1" />
<img width="713" src="https://github.com/user-attachments/assets/d696db42-bbfa-42fa-a0c4-1305db349f5a" />
<img width="706" src="https://github.com/user-attachments/assets/936bcd56-c9e7-4515-8f55-aaa66690cb04" />
<img width="713" src="https://github.com/user-attachments/assets/7bed9e0f-3741-4c29-a0fd-55a1403680a7" />
</details>

##### Shortcut pinned in the start menu

1. Right-click on the shortcut that you normally use to open the game.
2. Press the "Open file location" option.
3. A folder will open up in a new window; the shortcut for "The Sims 3" should be selected.
4. Right-click on "The Sims 3" shortcut.
5. Press the "Open file location" option.
6. The game's installation's `Game\Bin` folder will open up in a new window.
7. Press the "up arrow" button near the top left of the window to go up to the game's `Game` folder.
8. Press the "up arrow" button near the top left of the window to go up to the game's installation folder.
9. You can proceed to the [Installation Instructions section](#installation-instructions).

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="477" src="https://github.com/user-attachments/assets/f2a86b7a-bf12-4370-9487-e431313a0921" />
<img width="934" src="https://github.com/user-attachments/assets/80be604f-02cd-4052-9e2b-1a04773656c5" />
<img width="713" src="https://github.com/user-attachments/assets/d696db42-bbfa-42fa-a0c4-1305db349f5a" />
<img width="706" src="https://github.com/user-attachments/assets/936bcd56-c9e7-4515-8f55-aaa66690cb04" />
<img width="713" src="https://github.com/user-attachments/assets/7bed9e0f-3741-4c29-a0fd-55a1403680a7" />
</details>

##### Shortcut in the start menu that isn't pinned

1. Right-click on the shortcut that you normally use to open the game.
2. Select the "More" option.
3. Press the "Open file location" option.
4. A folder will open up in a new window; the shortcut for "The Sims 3" should be selected.
5. Right-click on "The Sims 3" shortcut.
6. Press the "Open file location" option.
7. The game's installation's `Game\Bin` folder will open up in a new window.
8. Press the "up arrow" button near the top left of the window to go up to the game's `Game` folder.
9. Press the "up arrow" button near the top left of the window to go up to the game's installation folder.
10. You can proceed to the [Installation Instructions section](#installation-instructions).

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="481" src="https://github.com/user-attachments/assets/73366290-f604-41c9-9e4e-e86a8bf2ef01" />
<img width="769" src="https://github.com/user-attachments/assets/ff19c11a-e360-435f-9a9f-79010822912a" />
<img width="713" src="https://github.com/user-attachments/assets/d696db42-bbfa-42fa-a0c4-1305db349f5a" />
<img width="706" src="https://github.com/user-attachments/assets/936bcd56-c9e7-4515-8f55-aaa66690cb04" />
<img width="713" src="https://github.com/user-attachments/assets/7bed9e0f-3741-4c29-a0fd-55a1403680a7" />
</details>

### Installation Instructions

To install a MonoPatcher plugin provided by a mod, follow these instructions:

#### MonoPatcher's files
If you have already installed MonoPatcher's `MonoPatcher.asi` file and `wininet.dll` file, you can proceed to the ["A MonoPatcher plugin's files" section](#a-mono-patcher-plugins-files).  
Otherwise, please follow these instructions:

1. Open your game's installation folder. (See the [previous section](#finding-your-games-installation-folder) for how to do that that.)
2. Open the `Game` folder.
3. Open the `Bin` folder.
4. Copy the `MonoPatcher.asi` file from the `Bin` folder in the `MTS_LazyDuchess_2245587_MonoPatcher.zip` file you downloaded into the game's `Bin` folder (which you opened in the previous step).
5. Copy the `wininet.dll` file from the `Bin` folder in the `MTS_LazyDuchess_2245587_MonoPatcher.zip` file you downloaded into the game's `Bin` folder (which you opened in the previous step).
6. MonoPatcher's file are now installed.

> [!NOTE]
> Please note that the `wininet.dll` file included with LazyDuchess's Smooth Patch is the same file as is included with MonoPatcher—MonoPatcher and the Smooth Patch are fully compatible with one another.

> [!NOTE]
> MonoPatcher's script mod is still required to be able to use MonoPatcher plugins, please refer to [MonoPatcher's Mod The Sims page](https://modthesims.info/d/687815) for how to install it.

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="713" src="https://github.com/user-attachments/assets/fb282b99-2a5a-4c3a-a81c-1ceddfc8a3b7" />
<img width="708" src="https://github.com/user-attachments/assets/208c7c7a-407b-4423-b1db-efbd9c79306f" />
<img width="711" src="https://github.com/user-attachments/assets/efc1b341-a52c-4811-b21c-f26a87bef8dd" />
</details>

#### A MonoPatcher plugin's files

1. Open your game's installation folder. (See the [previous section](#finding-your-games-installation-folder) for how to do that that.)
2. Open the `Game` folder.
3. Open the `Bin` folder.
4. Open the `MonoPatcher` folder; if no such folder exists, create it and then open it.
5. Open the `plugins` folder; if no such folder exists, create it and then open it.
6. Copy or move the mod's MonoPatcher plugin files into the `plugins` folder which you have just opened.
7. The MonoPatcher plugin is now installed.

<details>
<summary>Here are some screenshots illustrating the procedure: (press to open)</summary>
<img width="713" src="https://github.com/user-attachments/assets/fb282b99-2a5a-4c3a-a81c-1ceddfc8a3b7" />
<img width="708" src="https://github.com/user-attachments/assets/208c7c7a-407b-4423-b1db-efbd9c79306f" />
<img width="1073" src="https://github.com/user-attachments/assets/6219c857-9f3e-4fd8-ac89-a0395c5b52fd" />
<img width="514" src="https://github.com/user-attachments/assets/7e264dcd-bbb5-4c07-80be-667293c149b8" />
<img width="839" src="https://github.com/user-attachments/assets/592e57f9-3593-431c-a41c-e15d3a865e30" />
<img width="841" src="https://github.com/user-attachments/assets/85d4997b-7435-460e-a351-858001764dcf" />
<img width="510" src="https://github.com/user-attachments/assets/180b27e3-48d1-41b2-83ea-57e0b91ba7cb" />
<img width="788" src="https://github.com/user-attachments/assets/1089b7ec-5e93-4a5a-a7c3-95c983c14c2c" />
<img width="836" src="https://github.com/user-attachments/assets/a3d78f3f-b760-4fdd-808d-22e2bd2c19cd" />
<img width="833" src="https://github.com/user-attachments/assets/e80b6503-d36a-4657-83ac-bf09db2db45e" />
</details>
