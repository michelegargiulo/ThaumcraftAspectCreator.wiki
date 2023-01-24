# Welcome to the ThaumcraftAspectCreator wiki!

This wiki will guide you on how to make your custom Thaumcraft Aspects in your modpack.
It is a really simple process.

# Pre-requisites

## Dependencies
First things first, this mod requires Minecraft 1.12, Minecraft Forge 14.23.5.2860 and Thaumcraft BETA 26.
It is highly recommended to install Thaumic JEI to have all the registered Thaumcraft Aspect in JEI (Just Enough Items) or HEI (Had Enough Items).


# Requirements
There are no hard requirements, but for a better results you should at least provide one .png file for each aspect you add and a localized language string for the language you use in Minecraft. To load them both into Minecraft, a mod like Resource Loader is required. More details on that later.

## Installation
Install Forge, install Thaumcraft, preferably install also JEI/HEI and Resource Loader. Then drop this mod in the mods folder, as usual.

## Config Generation
As usual, run your Minecraft instance with this mod installed to generate the config file "thaumcraft_aspect_creator.cfg" in the config folder.


# Aspect Definition

## The Config File
It is used to define your custom aspects. The only config option is "Custom Aspects". It is a (initially empty) list of string. Each string you'll add represents an Aspect.
Each line should be in the format <name>;<color>;<aspect1>;<aspect2>
<name>: The name of the aspect. Should be all lowercase letters/numbers, without symbols or spaces
<color>: A HEX representation of color. For example, 0xFFFFFF is white
<aspect1>: The first ingredient aspect. Should not be null
<aspect2>: The second ingredient aspect. Should not be null

## An example config file
```
S:"Custom Aspects" <
    tempestas;0x4C2773;volatus;aqua
>
```
###NOTE:
The string parser ignores tabs, so you can improve the readability of your configs.

## Custom Aspect Ingredient Chain
The Custom Aspects will be added in the same order as they are defined in the configs.
The Custom Aspect is registered as soon as it is correctly parsed.
This means that you can create a Custom Aspect that is composed of previously-defined Custom Aspects
```
S:"Custom Aspects" <
    electricae;		0xF5FA51;	potentia;	motus
    fulgur;		0xFDFF89;	electricae;	aer
    tempestas;		0x4C2773;	aqua;		fulgur
>
```

## Custom Aspects Image Files
This is why you need Resource Loader. Resource Loader loads all the files inside your <minecraft instance>/resources folder. Thaumcraft Aspect Creator will use the textures insides the <minecraft instance>/resources/thaumcraftaspectcreator/textures folder.
At each Custom Aspect will be assigned the image <aspect name>.png in the above-mentioned path
For the example above, your minecraft instance should look something like:
```
<minecraft instance folder>
  resources
    thaumcraftaspectcreator
      textures
        electricae.png
        fulgur.png
        tempestas.png
```

## Image Style
You can download Images as .png in Thaumcraft Style for free at https://game-icons.net/
Customize your icon and download them as .png
To improve the results, use a White foreground, with a gray-ish foreground border and transparent background. It matches Thaumcraft Style icons better.

## Custom Aspect Localization
Thaumcraft automatically assigns an unlocalized string that represents the aspect description
For example Motus has "Movement, Animation" description
You'll need ResourceLoader for this as well.
Just add an xx_yy.lang file in <minecraft instance>/resources/minecraft/lang folder
xx_yy.lang is the localization file for the language you're localizing.
For US English, it is en_us.lang
Open the lang file with your preferred text editor and append the line
```tc.aspect.<aspect name>=Aspect Description```

For the above example, it would be:
```
tc.aspect.electricae'=Electricity
tc.aspect.fulgur'=Lightning, Bolt
tc.aspect.tempestas'=Storm, Turbolence
```


# Adding the new aspects to Items
This mod relies on the existing functionality of CraftTweaker and Modtweaker to add any of the new aspects to any item. See this page to [add aspects to items](https://docs.blamejared.com/1.12/en/Mods/Modtweaker/Thaumcraft/Aspects/Item_Aspects) for more details.

## Overwriting existing aspects
The setAspects function will overwrite the aspects of an IItemStack to have the ones you specify as the function parameters.
Take for example the GoldIngot. In Vanilla Thaumcraft, it has 10 Metallum and 5 Desiderium.
If you want to set aspect of the Gold Ingot to, say for example a custom aspect named Fulgur, write
```
<minecraft:gold_ingot>.setAspects(<aspect:fulgur>);
```

## Appending the aspects
As of version 1.1.0, it is not possible to append new aspects to the existing ones. It is required to use the setAspects function and passing the existing aspects of the item along with the new ones.
If we want to add 5 Fulgur to the existing 10 Metallum and 5 Desiderium, then write
```
<minecraft:gold_ingot>.setAspects(<aspect:metallum> * 10, <aspect:desiderium> * 5, <aspect:fulgur> * 5);
```


# Some final notes
I didn't test the behaviour of this mod if another mod creates an aspect with the same name before this one. It is generally unrecommended to add aspects that already exist in the game, and will probably result in a crash.
The same thing goes if you try to add an aspect with two ingredient aspects that already generate another aspect.
Lastly, if this mod has problem finding aspects that are added by other mods, it could be that the other mod gets loaded after this one. You could solve this problem by making this mod load last, by renaming the .jar file to something that starts with ZZZ, since forge tends to load mods in alphabetical order.

I made this mod for my own modpack, but you are free to use it in your modpack, even without my express permission, as long as the mod is downloaded from the CurseForge or Modrinth ecosystems.

Report bugs and suggestions in the issue tracker