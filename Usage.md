开始之前，你需要一些基础的Rimworld Xml mod的基本知识，但也不需要很多，只要会写About.xml和一个Def文件即可。参阅: [About.xml](https://rimworldwiki.com/wiki/Modding_Tutorials/About.xml), [Defs](https://rimworldwiki.com/wiki/Modding_Tutorials/Defs)

关于Def文件，可以参考mod内的ExampleDef.xml。
基本上参数内填的都是对应的Def的defName，例如faction内填的是FactionDef的defName。
race除外，race内是Thingdef的defName，或者说是PawnKindDef的race参数。

所有Def都可以在{Rimworld安装目录}\Data下找到，推荐使用Visual Studio Code，按Ctrl+Shift+F。

# 参数

如果参数没有被设置，那么该参数会按照原版逻辑生成。

## 1. 匹配

```xml
<faction>PlayerColony</faction>
<race>Human</race>
<pawnKind>Colonist</pawnKind>
```

生成世界人物时，系统通过这三个参数来匹配，只有匹配成功才可能生成。
匹配失败则按原版逻辑生成。
不设置的字段表示全匹配，例如以下代码表示匹配所有人类

```xml
<race>Human</race>
```

factionType用于模糊匹配faction。例如不同开局下，玩家faction的factionDef可能不是PlayerColony。
该参数的选项有： 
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

注意：生成人物时，可能会在意想不到的的地方生成，比如怀孕生下的孩子或者复制方尖碑（已修复），这可能会造成某些bug。这种情况下可以与我联系，我会修复。

## 2. 生成

```xml
<generateWeight>1</generateWeight>
<generateRate>0.8</generateRate><!--0 - 1-->
<isUnique>false</isUnique> 
```

generateWeight设置匹配到的配置的生成权重，权重越高越可能生成。
generateRate设置匹配到的配置的生成率，0~1之间。
isUnique设置Pawn是否唯一，唯一的Pawn只会被生成一次，例外是开局选人界面。

## 3. 异种人

```xml
<xenotype MayRequire="ludeon.rimworld.biotech">Pigskin</xenotype>
<customXenotype>testCustomXenotype</customXenotype>
```

需要生物科技DLC。
设置Pawn的xenotype。
customXenotype就是自定义异种的名字
目前customXenotype字段有些bug，有可能匹配不到自定义的异种。

customXenotype比xenotype的优先级高，如果customXenotype没有找到，则使用xenotype

## 4. 个人信息

```xml
<age>13.5</age>
<chronologicalAge>200</chronologicalAge>
<gender>2</gender>

<firstName>TestFirstName</firstName>
<nickName>TestNickName</nickName>
<lastName>TestLastName</lastName>

<recruitable>false</recruitable>
```

age: 生物年龄
chronologicalAge：历法年龄
gender：性别，填Female或Male， 1或2也可以。

firstName，nickName，lastName：角色名字

recruitable: 设置角色是否是死忠

## 5. 头和身体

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

hairColor，skinColor，favoriteColor使用RGB颜色
faceTatoo，bodyTatoo，favoriteColor需要文化DLC。

## 6. 背包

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

背包内分为三部分，武器、衣着和持有物。没有设置的部分会依照原版生成，设置了的部分则会覆盖原来的物品。

## 7. 能力、Hediffs、特质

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

技能部分只有定义了的部分会被覆盖
特性方面，如果是没有程度的特性比如Kind(善良),可以省略degree；如果是有程度的特性比如Nerves(意志坚定、意志紧张等)，必须设置degree，因为他们没有degree=0。例如Nerves的degree可以是-1，-2，1，2。

## 8. comps、技能 (高级)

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

原版游戏中可以通过PawnKindDef为Pawn增加能力，这个的写法是相同的。

原版游戏中似乎没有除了改写<ThingDef>以外的方法为Pawn添加comp。
该mod的写法与原版<TingDef>下<comps>的写法相同，会在Pawn生成时添加comp，不会覆盖原有的comp

这样可以保持原来的race的同时添加comp.

# Comps (高级)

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
该comp可以在角色左下角和信息页添加立绘
左下角的立绘默认显示图片的上部的 3/5, 高度固定是500.
信息页的立绘显示全部，透明度是0.5

stats内的参数指示角色立绘差分的绘制。

texture 字段支持绝对路径

## CompPawnVoice
```xml
<!-- Example -->
<li Class="FixedPawnGenerate.CompProperties_Tachie">
    <clipsPath>Pawn/Voices/Shiroko</clipsPath>
</li>
```
该Comp为角色添加各种语音，语音文件的路径需要按下面的格式放置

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

# Scenario (高级)

本mod提供一个自定义剧本的功能，只需要如下设置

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

需要ScenarioDef的Config pages项。
Class改为"FixedPawnGenerate.ScenPart_ConfigPage_ConfigureStartingFixedPawns"
def改为"ConfigPage_ConfigureStartingFixedPawns"。

pawnTags是开局选人界面对应位置的人物的tag，最好令pawnTags的项的数量与pawnChoiceCount一致
