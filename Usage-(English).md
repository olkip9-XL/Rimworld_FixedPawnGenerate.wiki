Before starting, you need some basic knowledge of Rimworld Xml modding, but not much, just how to write About.xml and a Def file. Refer to: [About.xml](https://rimworldwiki.com/wiki/Modding_Tutorials/About.xml), [Defs](https://rimworldwiki.com/wiki/Modding_Tutorials/Defs)

For Def files, you can refer to the ExampleDef.xml within the mod. 

Basically, the parameters filled in are the corresponding Def's defName, for example, the faction is filled with FactionDef's defName.
Except for race, the race is the defName of Thingdef, or the race parameter of PawnKindDef.

All Defs can be found under {Rimworld installation directory}\Data, it is recommended to use Visual Studio Code, press Ctrl+Shift+F.

# Params

    If the parameter is not set, it will be generated according to the original logic.

## 1. Match

```xml
<faction>PlayerColony</faction>
<race>Human</race>
<pawnKind>Colonist</pawnKind>
```

When generating world characters, the system matches through these three parameters, and only generates if the match is successful.
If the match fails, it generates according to the original logic.
Fields not set indicate a full match, for example, the following code matches all humans

```xml
<race>Human</race>
```

factionType is used for fuzzy matching of factions. For example, in different starting scenarios, the player's faction's factionDef may not be PlayerColony.
The options for this parameter are: 

Player,
Mechanoids,
Insects,
Ancients,
AncientsHostile,
Empire,
Pirates,
HoraxCult,
Entities,
TradersGuild,
Salvagers

Warming: When generating characters, they might appear in unexpected places, such as a child being born during pregnancy or a duplicated obelisk (now fixed). This could cause some bugs. In such cases, you can contact me, and I will fix it.

## 2. Generate Rate

```xml
<generateWeight>1</generateWeight>
<generateRate>0.8</generateRate><!--0 - 1-->
<isUnique>false</isUnique> 
```

generateWeight sets the generation weight of the matched configuration, the higher the weight, the more likely it is to generate.
generateRate sets the generation rate of the matched configuration, between 0~1.
isUnique sets whether the Pawn is unique, a unique Pawn will only be generated once, except in the starting character selection interface.

## 3. Xenotype

```xml
<xenotype MayRequire="ludeon.rimworld.biotech">Pigskin</xenotype>
<customXenotype>testCustomXenotype</customXenotype>
```

Requires the Biotech DLC.
Sets the Pawn's xenotype.
customXenotype is the name of your custom xenotype
Currently, the customXenotype field has some bugs, it may not match the custom xenotype.

customXenotype has a higher priority than xenotype. If customXenotype is not found, then xenotype will be used.

Forced dominant genes:：
```xml
<forcedGenes>
<li>Ears_Cat</li>
</forcedGenes>
```

Some xenotype genes that affect appearance may have multiple candidates, but only one can be dominant. This parameter can be used to force which gene is treated as the dominant one.

## 4. Personal Info

```xml
<age>13.5</age>
<chronologicalAge>200</chronologicalAge>
<gender>2</gender>

<firstName>TestFirstName</firstName>
<nickName>TestNickName</nickName>
<lastName>TestLastName</lastName>

<recruitable>false</recruitable>
```

age: Biological age
chronologicalAge: Chronological age
gender: Gender, fill in Female or Male, 1 or 2 is also possible.

firstName, nickName, lastName: Character's name

recruitable: Sets whether the character is recruitable

## 5. Head and Body

```xml
<beard>Anchor</beard>
<hair>Mop</hair>
<hairColor>(237, 202, 156)</hairColor>

<headType>Female_AverageWide</headType>
<faceTatoo MayRequire="ludeon.rimworld.ideology">Face_Pantheon</faceTatoo>

<bodyType>Male</bodyType>
<bodyTatoo MayRequire="ludeon.rimworld.ideology">Body_Tiger</bodyTatoo>
<skinColor>(155,155,155)</skinColor>

<childHood>ToxicChild96</childHood>
<adultHood>Archaeologist85</adultHood>

<favoriteColor MayRequire="ludeon.rimworld.ideology">(237, 202, 156)</favoriteColor>
```

hairColor, skinColor, favoriteColor use RGB colors
faceTatoo, bodyTatoo, favoriteColor require the Ideology DLC.

## 6. inventory

```xml
<equipment>
    <li>
        <thing>Gun_BoltActionRifle</thing>
        <biocoded>true</biocoded>
    </li>
    <!-- or -->
    <Gun_BoltActionRifle biocoded="true"/>
</equipment>
<inventory>
    <li>
        <thing>MealSurvivalPack</thing>
        <count>5</count>
    </li>
    <!-- or -->
    <MealSurvivalPack>5<MealSurvivalPack/>
</inventory>
<apparel>
    <li>
        <thing>Apparel_Pants</thing>
        <stuff>clothes</stuff>
        <quality>Normal</quality>
        <color>(255,255,255)</color>
    </li>
    <li>
        <thing>Apparel_BasicShirt</thing>
    </li>
</apparel>
```

The inventory is divided into three parts: weapons, clothing, and possessions. Parts not set will be generated according to the original, while set parts will override the original items.

## 7. Skills、Hediffs、Traits

```xml
<skills>
    <li>
        <skill>Shooting</skill>
        <level>10</level>
        <passion>0</passion>
    </li>
    <!-- or -->
    <Shooting>(10,0)</Shooting>
</skills>

<hediffs>
    <li>
        <hediff>Gunshot</hediff>
        <severity>0.5</severity>
        <bodyPart>Head</bodyPart>
    </li>
    <!-- or -->
    <Gunshot>(0.5,Head)</Gunshot>
</hediffs>

<traits>
    <li>
        <trait>Kind</trait>
    </li>
    <li>
        <trait>Nerves</trait>
        <degree>-1</degree>
    </li>
    <!-- or -->
    <Kind/>
    <Nerves>-1<Nerves/>
</traits>
```

Only the defined parts of skills will be overwritten
For traits, if it's a singular trait like Kind, the degree can be omitted; if it's a spectrum trait like Nerves, the degree must be set because they don't have a degree=0. For example, Nerves's degree can be -1, -2, 1, 2.

## 8. comps、abilities(Advance)

```xml
<abilities>
    <li>FireSpew</li>
</abilities>

<comps>
    <li Class="your CompProperties class name">
        <!-- 一些compclass的参数 -->
    </li>
</comps>
```

In the original game, abilities can be added to Pawn through PawnKindDef, the writing method is the same.

In the original game, there seems to be no method other than rewriting <ThingDef> to add comp to Pawn.
The writing method of this mod is the same as the <comps> under the original <ThingDef>, it will add comp when Pawn is generated, and will NOT overwrite the original comp

This allows to keep the original race while adding comp.

# Comps

## CompTachie

```xml
<--Example-->
<li Class="FixedPawnGenerate.CompProperties_Tachie">
    <texture>Tachie/Ayane</texture>
    <stats>
        <AboutToBreak>(113, 1034)</AboutToBreak>
        <Break>(113, 1026)</Break>
        <Drafted>(113, 1028)</Drafted>
        <Happy>(113, 1029)</Happy>
        <Roaming>(62, 1000)</Roaming>
        <Sleeping>(113, 1034)</Sleeping>
        <Stress>(113, 1028)</Stress>
        <Dying>(0,0)</Dying>
    </stats>

    <offsetX>100</offsetX>
    <offsetY>100</offsetY>
    <scale>1.5</scale>
</li>
```

This comp can add a character portrait to the lower left corner and the information page.
The portrait in the lower left corner defaults to showing the upper 3/5 of the image, with a fixed height of 500.
The portrait on the information page shows the entire image with an opacity of 0.5.

The parameters in stats indicate the drawing of the character portrait's different states.

texture field supports absolute paths.

## CompPawnVoice

```xml
<!-- Example -->
<li Class="FixedPawnGenerate.CompProperties_Tachie">
    <clipsPath>Pawn/Voices/Shiroko</clipsPath>
</li>
```

This comp adds various voices to the character. 
The voice files should be placed in the following directory structure:

Shiroko
├── Buffed
├──── file1.wav
├──── file2.wav
├── BuffSelf
├── Defense
├── Recovery
├── Skill
├── Damage
├── Move
├── Attack
├── Retire
├── Shout
├── Selected
├── Lobby
├── KilledPawn

## CompProperties_MirageApparel

Provides apparel mirage functionality for pawns. Pawns with this comp can switch their apparel mirage at the dressing table.

```xml
<!-- Example -->
<li Class="FixedPawnGenerate.CompProperties_MirageApparel">
    <overrideApparel>
        <li>ApparelA</li>
        <li>ApparelB</li>
    </overrideApparel>
</li>
```

If the pawn is generated using FixedPawnDef, the default apparel mirage is the apparels configured in the FixedPawnDef.

You can also use the `overrideApparel` parameter to override the default apparel settings.

## CompProperties_PawnFlight

Adds flight capability and a blur effect while flying. This comp depends on the original flight system.

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `blurCount` | `int` | `3` | Maximum number of flight blur effects. |
| `blurInterval` | `int` | `10` | Interval between generated flight blur effects (ticks). |
| `blurAlpha` | `FloatRange` | `0.5f` to `1f` | Opacity range of the flight blur effect. |
| `takeOffIconPath` | `string` | `UI/Icon/TakeOff` | Resource path for the takeoff command icon. Usually no need to modify. |
| `landIconPath` | `string` | `UI/Icon/Land` | Resource path for the landing command icon. Usually no need to modify. |
| `takeOffLabel` | `string` | `TakeOff` | Text label for the takeoff command. |
| `landLabel` | `string` | `Land` | Text label for the landing command. |
| `takeOffDesc` | `string` | `TakeOffDesc` | Description text for the takeoff command. |
| `landDesc` | `string` | `LandDesc` | Description text for the landing command. |
| `showGizmo` | `bool` | `true` | Whether to display the takeoff and landing button. |
| `flyingHediff` | `HediffDef` | None | Hediff added while the pawn is flying. |
| `maxFlightTime` | `float` | `9999f` | Maximum flight duration per flight (ticks). |
| `flyingEffecter` | `EffecterDef` | None | Effect generated while flying. |
| `flyingEffecterSpawnRadius` | `float` | `1f` | Spawn radius of the flight effect. |
| `flyingEffecterSpawnInterval` | `int` | `10` | Interval between spawned flight effects (ticks). |

## CompProperties_ThingTrail

Adds a trailing object effect for pawns. When this comp and CompProperties_PawnFlight coexist, the trail effect is automatically switched when the flight state changes.

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `trailTexturePath` | `string` | None | Texture path. |
| `shaderType` | `ShaderTypeDef` | None | Shader type used by the trail. |
| `shaderParameters` | `List<ShaderParameter>` | None | List of shader parameters. |
| `widthCurve` | `SimpleCurve` | None | Curve describing how trail width changes over time. |
| `transparencyCurve` | `SimpleCurve` | None | Curve describing how trail transparency changes over time. |
| `color` | `Color` | `Color.white` | Trail color. |
| `altitudeLayer` | `AltitudeLayer` | `AltitudeLayer.Projectile` | Height layer of the trail. |
| `altitudeOffset` | `float` | `0f` | Height offset of the trail. |
| `lifeTimeTicks` | `int` | `72` | Lifetime of the trail (ticks). |
| `defaultActive` | `bool` | `true` | Whether the trail is active by default. |
| `samplesPerTick` | `int` | `1` | Number of samples per tick. More samples create a smoother trail, but at higher performance cost. |
| `trailFleck` | `FleckDef` | None | Fleck used inside the trail, often for spark effects. |
| `trailFleckChanceCurve` | `SimpleCurve` | None | Probability curve for the trail fleck to appear. |


# Scenario

This mod provides a custom scenario feature, which only requires the following settings:
```xml
<!-- Config pages -->
<li Class="FixedPawnGenerate.ScenPart_ConfigPage_ConfigureStartingFixedPawns"> <--change class-->
    <def>ConfigPage_ConfigureStartingFixedPawns</def> <--change def-->
    <pawnCount>4</pawnCount>
    <pawnChoiceCount>8</pawnChoiceCount>
    <pawnTags> <--add pawnTags-->
        <li/> <--Default-->
        <li>your FixedPawnDef's tag1</li>
        <li>your FixedPawnDef's tag1</li>
        <li>your FixedPawnDef's tag2</li>
        <li>your FixedPawnDef's tag3</li>
        <li>your FixedPawnDef's tag4</li>
        <li>your FixedPawnDef's tag5</li>
        <li>your FixedPawnDef's tag5</li>
    </pawnTags>
</li>
```
