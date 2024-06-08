# 生物群落
- Meadows  <!-- 草地 -->
- Swamp  <!-- 沼泽 -->
- Mountain  <!-- 山脉 -->
- BlackForest  <!-- 黑森林 -->
- Plains  <!-- 平原 -->
- AshLands  <!-- 灰烬之地 -->
- DeepNorth  <!-- 深北 -->
- Ocean  <!-- 海洋 -->
- Mistlands  <!-- 迷雾之地 -->

# 全局键

- defeated_eikthyr  <!-- 战胜艾克希尔 -->
- defeated_gdking  <!-- 战胜格德尔金 -->
- defeated_bonemass  <!-- 战胜骨块大师 -->
- defeated_dragon  <!-- 战胜巨龙 -->
- defeated_goblinking  <!-- 战胜哥布林之王 -->
- defeated_queen  <!-- 战胜女王 -->
- defeated_hive  <!-- 战胜蜂巢 -->
- KilledTroll  <!-- 击杀巨魔 -->
- killed_surtling  <!-- 击杀熔岩球 -->
- KilledBat  <!-- 击杀蝙蝠 -->
- hildir1  <!-- 希尔迪尔1 -->
- hildir2  <!-- 希尔迪尔2 -->
- hildir3  <!-- 希尔迪尔3 -->
- BossHildir1  <!-- 希尔迪尔首领1 -->
- BossHildir2  <!-- 希尔迪尔首领2 -->
- BossHildir3  <!-- 希尔迪尔首领3 -->

其他键可以通过控制台命令或其他模组手动创建。

# 环境
- Clear  <!-- 晴朗 -->
- Twilight_Clear  <!-- 黄昏_晴朗 -->
- Misty  <!-- 多雾 -->
- Darklands_dark  <!-- 黑暗之地_黑暗 -->
- Heath clear  <!-- 草原晴朗 -->
- DeepForest Mist  <!-- 深森雾 -->
- GDKing  <!-- 格德尔金之王 -->
- Rain  <!-- 雨 -->
- LightRain  <!-- 小雨 -->
- ThunderStorm  <!-- 雷暴 -->
- Eikthyr  <!-- 艾克希尔 -->
- GoblinKing  <!-- 哥布林之王 -->
- nofogts  <!-- 无雾态 -->
- SwampRain  <!-- 沼泽雨 -->
- Bonemass  <!-- 骨块大师 -->
- Snow  <!-- 雪 -->
- Twilight_Snow  <!-- 黄昏_雪 -->
- Twilight_SnowStorm  <!-- 黄昏_暴风雪 -->
- SnowStorm  <!-- 暴风雪 -->
- Moder  <!-- 莫德尔 -->
- Ashrain  <!-- 灰烬之雨 -->
- Crypt  <!-- 地下墓穴 -->
- SunkenCrypt  <!-- 沉没的地下墓穴 -->

# 派系
- Players  <!-- 玩家 -->
- AnimalsVeg  <!-- 动植物 -->
- ForestMonsters  <!-- 森林怪物 -->
- Undead  <!-- 不死族 -->
- Demon  <!-- 恶魔 -->
- MountainMonsters  <!-- 山脉怪物 -->
- SeaMonsters  <!-- 海洋怪物 -->
- PlainsMonsters  <!-- 平原怪物 -->
- Boss  <!-- 首领 -->
- MistlandsMonsters  <!-- 迷雾地带怪物 -->
- Dverger  <!-- 矮人 -->

# 状态效果
Valheim 状态效果选项不易识别。但这是至少一些可能性的列表。
- Burning  <!-- 燃烧 -->
- Spirit  <!-- 灵魂 -->
- Poison  <!-- 中毒 -->
- Frost  <!-- 冰冻 -->
- Lightning  <!-- 闪电 -->
- Smoked  <!-- 熏烤 -->
- Wet  <!-- 湿润 -->
- Rested  <!-- 休息 -->
- Shelter  <!-- 庇护 -->
- CampFire  <!-- 营火 -->
- Resting  <!-- 休息中 -->
- Cold  <!-- 寒冷 -->
- Freezing  <!-- 冰冻 -->
- Encumbered  <!-- 负重 -->
- SoftDeath  <!-- 柔软死亡 -->

# 噪音
噪音是根据玩家执行的某些活动设置的。它直接设置，不会累积，这意味着玩家砍树时每一下都会产生相同的100的噪音，而不会逐渐增加。

某些生物将噪音视为“声音范围”。这意味着如果噪音大于它们的“听觉”设置，并且“噪音”在生物的范围内（100的噪音对应100米），它们将做出反应。

如果没有执行任何动作，噪音会不断衰减。
已知噪音的原因：
- Dodge: 5  <!-- 闪避：5 -->
- Punching: 5  <!-- 击打：5 -->
- Walking: 15  <!-- 行走：15 -->
- Running: 30  <!-- 奔跑：30 -->
- Jumping: 30  <!-- 跳跃：30 -->
- Chopping / Pickaxing: 40  <!-- 砍伐/挖掘：40 -->
- Remove building piece: 50  <!-- 拆除建筑：50 -->
- Chopping trees: 100  <!-- 砍树：100 -->
- Breaking rocks: 100  <!-- 破碎岩石：100 -->

此外，每次攻击都会有击中噪音和挥动噪音。默认情况下，这分别是30和10，但对于每种攻击类型可能会有所不同。