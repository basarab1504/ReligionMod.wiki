## Let's start

Basically all the work we want to do - create 3 new files and have an option to start it in Rimworld. So let's make it fast. Get down into Mods folder inside Rimworld game folder (Steam\steamapps\common\RimWorld\Mods\Religion) and create new folder and call it whatever you want to call your new religion mod. 

Okay. Now we have to make new folder in our mod folder and call it About. Inside this folder we simply put new xml file and name it like "About.xml". All stuff inside:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ModMetaData>
  <name>YourCoolModName</name>
  <author>YourCoolName</author>
  <url>PutURLIfYouHaveOneToYourMod</url>
  <supportedVersions><li>1.0</li></supportedVersions>
  <description>CoolDescriptionOfYourMod</description>
</ModMetaData>
```
Back in our main mod folder. Create a new folders and files:

```
ThingDefs
-ThingDefs_Books
--ThingDefs_Books.xml
-ThingDefs_Relics
--ThingDefs_Relics.xml
-TraitDefs
--TraitDefs_Religion.xml
```

Now you are able to make some steps and jump forward in another article.