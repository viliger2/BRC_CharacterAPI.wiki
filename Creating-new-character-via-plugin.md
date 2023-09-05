Okay lads, I heard you loud and clear, you want a tutorial and you will get one.

First things first, we need Unity and Visual Studio. You only need Visual Studio if you want to build a plugin. If you don't, refer to [this](#I-don-t-want-to-install-Visual-Studio-It-is-too-complicated-for-me) part after making character prefab. Lets start with Unity.

## Installing Unity
BRC uses Unity version 2021.3.27, you have two options of installing needed version. You either install it manually from [here](https://unity.com/releases/editor/archive) by finding needed version and clicking "Downloads" - "Unity Installer 64bit"

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/53e3d613-74c6-44c4-a666-cecf9612c2e3)

or you [download and install Unity Hub](https://unity.com/download), open it and then go back to the same archive page where you can download it manually and instead click Unity Hub button. That will open installation window in Unity Hub (ignore the version, I selected different one since I already have 2021.3.27 installed)

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/c6fc0de5-58c6-4fc9-9157-bd77755c0adf)

We don't need anything other than basic Editor, but notice that it also offers installing Visual Studio. Chances are a lot of you already have it, since it ticks it by default. While you don't need it for model replacement methods, we need it for this guide, so this is the easiest way for you to install it. If you still want to install it manually then read the next part.

## Installing Visual Studio

I'll start by saying that you can probably use Visual Studio Code, but if you want and can use it, you probably don't need my help explaining how to set it up for Unity and C#. This guide won't cover VSCode, can't help you with it.

If you installed it with Unity pretty sure it does everything for you, you just need to click "Next" a couple of times. If you need (or want, idc) to install it manually, get it from [here](https://visualstudio.microsoft.com/vs/community/).

Once opened, you will see this window

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/01d4704a-fcf3-4a1d-aa68-0afe2216764f)

Scroll down, find ".NET Desktom development", tick it (thanks to Pouch for telling me about this)

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/f79f2e16-4775-4452-8c46-e73f1198c594)

then find "Game development with Unity", tick it too

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/636fb6f9-399c-4ece-a54c-d18f02e92bc1)

Then go to "Individual component" and find .NET Framework version 4.6.2. Technically game targets 4.6 but we can get away with 4.6.2. Tick both boxes

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/67735528-2674-40e3-b8c9-fbc907d6174c)

Your installation details should look something like this

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/01b571ca-5292-4ded-8446-551490c69c7e)

Click install and wait. It will take a while, in the meantime you can prepare your model.

## Model

Preparing your model is no different from how it used to be for model replacement methods. There is a videoguide by TheSmallBlue that will lead you through the process of setting up your model and bones, I won't go into detail about that here and will just link the video.

https://www.youtube.com/watch?v=BoFOzLmoFgA

Remember to read the description and read FAQ on BRC-ModelReplacement github page, it explains some of the common issues that people encounter when exporting from Blender to Unity. 

Download CharacterAPI repository and open the example project. You can find it in BRC_CharacterAPI_ExamplePlugin/ExamplePluginUnity/. It might ask you for git (it shouldn't, since I fixed it but you never know), if it does - say no, since we don't need it. Export your prepared model from Blender to this project.

Some of the things from here on might mirror things said in the video, but they are important. Once our model is in Unity, we can start setting up our asset bundle. Start by selecting your character fbx file, we need to make sure that "Read/Write" is enabled 

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/20cda752-dcbd-4b2a-9452-f1509804141b)

After that go to "Rig", make sure your animation type is Humanoid and click Apply, then Configure. If you did it before, then Apply won't be selectable and just click Configure.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/c89b67d1-5d63-4d28-9f9f-b3f22fbe3fc2)

This will open Avatar Configuration and you need to make sure that all necessary bones are filled for the model, it will ensure that your model is compatible with BRC animations. Necessary bones are marked by solid circles, striped circles are optional and might get you better animation quality, I am not sure.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/7e3245c2-b8e4-4133-8651-cf8b16bf62f2)

If you had to change bone structure remember to click Apply below and and go back to the main editor by clicking small arrow pointing to the left in top left corner, next to Avatar Configuration. Drag your model do the scene, if you followed the video your model structure should look something like this.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/f8d87922-7498-426f-aa53-50174328a7aa)

What is important is that your mesh should be named "mesh" and your first bone should be named "root". HOWEVER, if you try to rename it in Unity IT WILL BREAK YOUR AVATAR and animations will not work. If you don't have those then go back to Blender and fix it there. The same goes for each individual bone.

You can test if your model is ready for animations by dragging BobAnim from animation tester folder into Animator of your model, if it dances and has no visible glitches then we got the bone structure right.

Now comes the part of adding nessesary transforms to your prefab. It was also covered in the video, but you can just copy it from Beat example. Remember, that after copying them to our model each position remains relative to old model, so we need to readjust their position. 

For handllK, handrIK, phoneDirectionRoot, skateboard and bmxFrame all positions should be zero, while rotations is something you will have to figure our for your own model, they should be basically at your character's feet, directly in the center of the model. They should also have -90 rotation by Z axis. propl and propr you have to setup yourself, since they should be roughly somewhere where you want your character to hold phone and spray can, however the rotations are tricky, since they, in conjunction with phoneDirection inside phoneDirectionRoot, are used to determine not only position, but also angle of your phone and spraycan. And while position of spraycan is not that important, phone has a camera and it actually uses position of the camera on the model to take pictures. So scuffed position will mean broken selfies. 

The sad part is that as of writing this guide I wasn't able to find a way to guarantee that your positions will be 100% correct, like I did with skates (about that later). I will take a look at how BrcCustomCharacters does it and try to replicate it. 

After all is setup your character hierarchy should looks something like this

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/14339878-5a02-4d30-be1b-4708e78c2fca)

Once it all done, make a prefab by dragging the object from the list into the bottom part, where your assets are. This will create a prefab, it might ask you if you want original or variant prefab, we need original. Once prefab is done, click on it and in the bottom right corner you will see a small menu called "AssetBundle". Click on "None", select "New", enter the name of your asset bundle. Now we are done with preparting the model, now it is time for materials.

## Materials

Go back to our original fbx and got to "Materials" tab. Click on "Extract materials" and select where you want it to be. Find that material and add itto our prefab just like with the model. This material is our skin. For each skin (up to 4) we need different materials. You can just copy your existing material and replace the texture with another, adding it to prefab. You can use Standard as a shader, it will get replaced with in-game shader once the model is loaded.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/43526b6a-090b-424b-9127-39fe6e9c43d4)

## Sounds (optional)

Example Unity project comes with 2 things that you need for sounds - folder structure and build script. 

Folder structure looks like this

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/ef408d7d-e314-4794-80a4-1ca0799fadf7)

each folder represents a set of sounds for the character in specific situations:
* VoiceBoostTrick - plays when you do boost trick
* VoiceCombo - plays when you do basic combo (tilt on an angle or jump on billboard)
* VoiceDie - plays when character dies
* VoiceFallingDamage - plays when character falls to bottomless pit. Oh shiiiiiiii...
* VoiceGetHit - plays when character gets hit by police
* VoiceJump - plays when character jump
* VoiceTalk - plays when you select a character, when you start dancing, when you "talk" to them (you can't really talk to modded characters since they are not placed in hideout)

You need to place sounds for each event in their corresponding folders. The game can use ogg and wav at the very least.

Next step is very important. If you don't use example Unity project, then you have to copy script BuildAssetBundles.cs from Editor folder to your project and put it in Editor folder. This will give you new menu option "Prep Audio for Bundle". Now, after you put all sound files in correct folders, right click anywhere and select "Prep Audio for Bundle". This will rename files according to what I need to make sure I can find them in your asset bundle. If should start looking something like this.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/fe1e969b-58cb-4b13-9817-83a8cd343da9)

If your files have postfixes on them - you did everything correctly. Now mark all soundfiles to your asset bundle. You can select multiple files with Shift-Click. **Marking folders won't work.**

## Personal graffiti (optional)

You add custom personal graffiti. In-game personal graffiti are 256x256 images, your source image can be smaller (I use original JSR assets which are 128x128), can be larger, just to look good it needs to be square. Import your image into the project, select the image and remember to select "Alpha Source" as "Input Texture Alpha". Other than that you can leave everything as default, maybe change compression and resize algorithms, but that is up to you. Make a new material (you can copy Beat's graffiti) and use your image as source texture. Add BOTH material and source image to your asset bundle.

## About shaders

You might've noticed that example project has "Reptile shaders". Those are dummy shaders and it doesn't matter if you use them or Standard shader, they will get replaced during runtime anyway.

## Building asset bundle

Once everything you want is added to your asset bundle, it is time to build it. Right click anywhere in your assets and select "Build AssetBundles". This will create asset bundles in AssetBundles folder of your project. You will have two files, both named after how you named your bundle and one of them is MANIFEST file.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/45eb21a2-1c00-4711-8496-f9810c1ba874)

MANIFEST contains information about files that you added to your bundle manually. However, when building bundle everything that is needed for your bundle to function is added automatically. So if you open manifest with notepad, you will see that, for example, texture for your graffiti is there among assets, but texture for your character is not. Here is an example for Gum

```
Assets:
- Assets/JSR/Gum/gum.prefab
- Assets/JSR/Gum/Materials/GumMaterial.mat
- Assets/JSR/Gum/Textures/U_GRF.0074.png
- Assets/JSR/Gum/Materials/gumGraffiti.mat
```
gum.prefab is our main prefab with model and bones,
GumMaterial.mat is our character material, essentially one outfit,
U_GRF.0074.png is texture for graffiti,
gumGraffiti.mat is graffiti materialю

All of this is important, note the names, because now you will start building your plugin.

## Building a plugin

Open BRC_CharacterAPI_ExamplePlugin.sln file inside BRC_CharacterAPI_ExamplePlugin folder, this will open VisualStudio. If you start it the first time it might ask you to create an account or some bullshit, you can ignore it and close the window. Here is the entire code of the file.

```csharp
using BepInEx;
using MonoMod.Cil;
using UnityEngine.TextCore.Text;
using UnityEngine;
using Reptile;
using CharacterAPI;

namespace BeatCharacterAPI
{
    [BepInPlugin(ModGuid, ModName, ModVer)]
    [BepInDependency("com.Viliger.CharacterAPI")]
    public class CharacterAPIExamplePlugin : BaseUnityPlugin
    {
        public const string ModGuid = "com.Viliger.CharacterAPI_Beat";
        public const string ModName = "CharacterAPI_Beat";
        public const string ModVer = "0.9.0";

        public void Awake()
        {
            AssetBundle bundle = AssetBundle.LoadFromFile(System.IO.Path.Combine(System.IO.Path.GetDirectoryName(Info.Location), "beat"));

            ModdedCharacterConstructor beat = new ModdedCharacterConstructor();
            beat.characterName = "Beat";
            beat.characterPrefab = bundle.LoadAsset<GameObject>("beat_no_blades");
            beat.defaultOutfit = 0;
            beat.defaultMoveStyle = MoveStyle.INLINE;
            beat.freestyleType = ModdedCharacterConstructor.FreestyleType.freestyle16;
            beat.bounceType = ModdedCharacterConstructor.BounceType.softbounce3;
            beat.AddOutfit(bundle.LoadAsset<Material>("beatDefault.mat"), "Jet Set");
            beat.AddOutfit(bundle.LoadAsset<Material>("beatFuture.mat"), "Future");
            beat.AddOutfit(bundle.LoadAsset<Material>("beatCombo.mat"), "Combo");
            beat.AddOutfit(bundle.LoadAsset<Material>("beatCorn.mat"), "Corn");
            beat.AddPersonalGraffiti("Beat", "Beat", bundle.LoadAsset<Material>("beatGraffiti.mat"), bundle.LoadAsset<Texture>("graffitiTexture.png"));
            //beat.personalGraffitiBase = Characters.blockGuy;
            beat.audioClips = bundle.LoadAllAssets<AudioClip>().ToList();
            //beat.tempAudioBase = Characters.legendFace;

            beat.CreateModdedCharacter();
        }
    }
}
```
While the project has extensive comments for each line, I will still walk through the basics of what you need to change.

```public class CharacterAPIExamplePlugin : BaseUnityPlugin```

Right click on CharacterAPIExamplePlugin, rename it to pretty much whatever you want, just make use it is unique and it can't have spaces.

```public const string ModGuid = "com.Viliger.CharacterAPI_Beat";```

Change it to also be unique, replace Viliger with your name (if you want, you can remove it) and replace "CharacterAPI_Beat" with your mod name.

```public const string ModName = "CharacterAPI_Beat";```

Change it to your mod's name.

```public const string ModVer = "0.9.0";```

Mod version, self explanatory, remember to update it everytime you make a new release.

```AssetBundle bundle = AssetBundle.LoadFromFile(System.IO.Path.Combine(System.IO.Path.GetDirectoryName(Info.Location), "beat"));```

Replace "beat" with the name of your asset bundle. 

```beat.characterName = "Beat";```

Name of you character, will show up on character select screen.

```beat.characterPrefab = bundle.LoadAsset<GameObject>("beat_no_blades");```

This will load our prefab to be used as a model, replace "beat_no_blades" with the name of your prefab that we noted earlier. Adding .prefab at the end is not important, but if your assets have the same name (like material and prefab, for example), you might have to do it, otherwise you might encounter errors.

```beat.defaultOutfit = 0;```

Character's default outfit, can be values from 0 to 3.

```beat.defaultMoveStyle = MoveStyle.INLINE;```

Character's default movestyle. INLINE are skates, BMX is bike and SKATEBOARD is skateboard. Do not use other values. You can put cursor before ```MoveStyle.``` and press Ctrl+Space, it will show you potential values and you can select it from there.

```
beat.freestyleType = ModdedCharacterConstructor.FreestyleType.freestyle16;
beat.bounceType = ModdedCharacterConstructor.BounceType.softbounce3;
```
freestyle determines what your character does when you didn't pick it and it is left on the dance pad to, well, dance. bounce is what moves character makes when hovered over (but not selected) on character select screen. To my knowledge, dance that character does after selecting is random.

```
beat.AddOutfit(bundle.LoadAsset<Material>("beatDefault.mat"), "Jet Set");
beat.AddOutfit(bundle.LoadAsset<Material>("beatFuture.mat"), "Future");
beat.AddOutfit(bundle.LoadAsset<Material>("beatCombo.mat"), "Combo");
beat.AddOutfit(bundle.LoadAsset<Material>("beatCorn.mat"), "Corn");
```

Here come the outfits. Each line adds another outfit via sepatare, you can't have more than 4. ```bundle.LoadAsset<Material>("beatDefault.mat")``` loads your outfit material, replace ```beatDefault.mat``` with your material name. ```"Jet Set"``` is outfit's name, if you want to use game's nomenclature of seasons, then leave it blank, like this

```beat.AddOutfit(bundle.LoadAsset<Material>("beatDefault.mat"));```

Note, that outfits go in order of Spring, Summer, Autumn and Winter, so if you want specific outfit have specific default name, then add them in the order you want.

If you don't want to add multiple outfits you can just remove unnecessary lines, however, this will result that you will get the same outfit repeated on outfit select screen. And if you add, lets say 3, then they will go in circle, first 3 will be correct and the 4th will be first outfit again.

```beat.AddPersonalGraffiti("Beat", "Beat", bundle.LoadAsset<Material>("beatGraffiti.mat"), bundle.LoadAsset<Texture>("graffitiTexture.png"));```

This line adds your graffiti, if you don't want your character to have a graffiti, then you can remove the line entirely or comment it. First ```"Beat"``` is the name of graffiti, you will see it in bottom left corner upon applying it, second ```"Beat"``` is author's name. For now, I am not sure where it is used, probably in your phone, but personal graffiti do not show up there, so we add it just to be safe. ```bundle.LoadAsset<Material>("beatGraffiti.mat")``` is your grafitti's material, ```bundle.LoadAsset<Texture>("graffitiTexture.png")``` is your graffiti's texture. Replace the names with the ones from your prefab.

If you don't want to use custom graffiti and want to use someone else's from the base game then remove\comment the line above and uncomment this line 

```//beat.personalGraffitiBase = Characters.blockGuy;```

by removing ```//```. This will use another character as a base. Please note that adding non-playable character can result in crashes, it was not tested. Characters with their names in the code can be found [here](https://cdn.discordapp.com/attachments/506130403271245825/1143345004534845490/SPOILER_VisualListBRCswitchplays.png).

```beat.audioClips = bundle.LoadAllAssets<AudioClip>().ToList();```

This will add all of your sounds to the character. Sounds that were not properly renamed will be ignored and will only take up memory. If you don't want to use custom sounds commend the line above and uncomment the following line

```//beat.tempAudioBase = Characters.legendFace;```

It will serve as audio base for our character. You can find list of all characters just a bit above, at personal graffiti line.

```beat.CreateModdedCharacter();```

This line adds your character to the game. Once you made necessary adjustments, it is time to build your plugin.

## Compiling a plugin

At the top change from Debug to Release.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/b77ddd41-e89e-4943-b8e2-cd16e740f4eb)

In the top menu select Build - Rebuild Solution.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/ff405f6e-1c28-416a-a5ee-10b46094eef2)

You should have something like this in your Output.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/5eba5ceb-f775-4892-aa14-6aeb0ec1edb1)

Go to that folder and you will find loads of dlls (I wasn't able to fix it sadly). What we want is dll named the same as our project.

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/b80525ec-1def-4b8b-bfe7-919a19621ade)

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/06b37cf3-a07c-43b4-b4bf-ce3e17a6d013)

If you renamed your project then dll will have a different name. Copy this dll to a new folder somewhere. And put your asset bundle in the same folder. You will get something like this. 

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/aa1d9300-f957-4b0b-a95f-37c55fddf05c)

Now copy this folder to ```<BepinEXlocation>\plugins```. Make sure you also have CharacterAPI and its dependencies installed. The easiest way would be to create a new profile in r2modman for mod testing, install CharacterAPI, then go to r2modman settings, click on Browse Profile Folder

![image](https://github.com/viliger2/BRC_CharacterAPI/assets/53978306/6ee5bec0-2647-4479-996d-d85aca6d344f)

and from there go to ```BepinEx\plugins``` and copy our folder there.

Now you can start your modded game from r2modman and your brand new character should be added to the roster. If it doesn't - check BepinEx log (console window that opens up on starting modded game), check for errors, double check your asset names in Unity and code. If it still doesn't work - tag me on BRC discord with a log and I'll see if I can help. If you think you've encountered an error with either example plugin or CharacterAPI - create an issue.

# FAQ

## Help, my skates are at wrong angles\float near my character feet

Refer to [this](https://github.com/viliger2/BRC_CharacterAPI/wiki/Why-are-my-skates-at-the-wrong-angle%3F) wiki page for information

## I don't want to install Visual Studio\It is too complicated for me

I am happy to report that [ActualMandM](https://github.com/ActualMandM) made a pluginless loader for CharacterAPI named [BRC_CharacterLoader](https://thunderstore.io/c/bomb-rush-cyberfunk/p/MandM/BRC_CharacterLoader/) (it should've been named better tbh, people might get confused).  You can follow this guide right up until the part that cover building a plugin and instead use json from BRC_CharacterLoader page. Read the mod page for more information.

## I have issues with my model

I am not a modeler, I can't really help you. Check FAQ in BRC-ModelReplacement github page, it has some basic issues covered.