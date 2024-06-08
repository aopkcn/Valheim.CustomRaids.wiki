突袭由两部分组成。第一部分是主要的突袭描述，包含突袭名称的规则和触发它的一般条件。第二部分是每个在突袭活动期间生成的怪物，需要单独添加和配置。

因此，创建一次突袭涉及以下步骤：

1. 添加一个包含一般突袭配置的突袭部分


``` INI 
[你的突袭名称]
Enabled=true
Name=我的突袭
... 附加配置
``` 

2. 添加生成到突袭事件.
``` INI
[你的突袭名称.索引]
Enabled=true
Name=尸鬼派对时间
PrefabName=Draugr
MaxSpawned=500
... 附加配置
```

对于同一突袭事件中的其他生成，重复步骤2。只需确保每次都增加索引。

对于多个突袭，从步骤1开始重复。

## 补充突袭文件 "custom_raids.supplemental.my_raid_name.cfg"

和主要的突袭文件 (custom_raids.raids.cfg) 完全一样。这只是为了便于分成多个文件，并且便于其他人轻松地将新突袭添加到自定义突袭中。


## 示例

```INI
[Example_Raid]
Enabled = true
Name = Example1
Random = true
NearBaseOnly = false
RaidFrequency = 0.1
RaidChance = 100

[Example_Raid.0]
PrefabName = Skeleton
HuntPlayer = true
MaxSpawned = 10
SpawnInterval = 2
SpawnChancePerInterval = 100
```

## 示例 - 禁用巨魔

``` INI
[foresttrolls]
Name=foresttrolls
Enabled=false
```

## 突袭选项

所有设置都是可选的。如果缺少任何设置，将使用默认值。但请注意，不可能覆盖现有突袭的个别设置，对于任何缺少的设置，也将使用默认值进行覆盖。

| 设置 | 类型 | 默认值 | 示例 | 描述 | 版本 |
| ------- | ---- | ------- | ------- | ----------- | ------- |
| Name | 字符串 | Deer Army | DoubleTroll | 事件名称。将覆盖具有相同名称的现有突袭 | 1.0 |
| Enabled | 布尔值 | true | false | 启用/禁用突袭 | 1.0 |
| Duration | 浮点数 | 90 | 3600 | 突袭持续时间（以秒为单位） | 1.0 |
| StartMessage | 字符串 | Raid start | Incoming massacre! | 突袭开始时显示的消息 | 1.0 |
| EndMessage | 字符串 | Raid done | This party is over! | 突袭结束时显示的消息 | 1.0 |
| NearBaseOnly | 布尔值 | true | false | 仅在基地附近生成突袭 | 1.3 |
| RequiredGlobalKeys | 字符串 | | defeated_bonemass, defeated_dragon | 所需的全局键列表。不需要则留空 | 1.0 |
| NotRequiredGlobalKeys | 字符串 | | defeated_bonemass, defeated_dragon | 禁用突袭的全局键列表 | 1.0 |
| RequireOneOfGlobalKeys | 字符串 | | defeated_bonemass, defeated_gdking | 必需的全局键列表之一。不需要则留空 | 1.3 |
| PauseIfNoPlayerInArea | 布尔值 | true | false | 当附近没有玩家时，突袭计时器暂停 | 1.0 |
| ForceEnvironment | 字符串 | | Misty | 突袭期间设置的天气/环境名称 | 1.0 |
| ForceMusic | 字符串 | CombatEventL1 | CombatEventL2 | 突袭期间播放的音乐名称 | 1.0 |
| Random | 布尔值 | true | false | 设置突袭是否为随机。例如，首领战是突袭，但不是随机的 | 1.0 |
| Biomes | 字符串 | | Meadows, BlackForest | 启用突袭的生物群系列表。留空表示所有生物群系都允许 | 1.1 |
| CanStartDuringDay | 布尔值 | true | false | 白天可以开始突袭 | 1.3 |
| CanStartDuringNight | 布尔值 | true | false | 夜晚可以开始突袭 | 1.3 |
| Faction | 字符串 | Boss | ForestMonsters | 为突袭中的所有实体分配一个单独的派系 |  1.3 |
| RaidFrequency | 浮点数 | 46 | 120 | 检查突袭运行的分钟数。0使用游戏默认值（46分钟）。仅当在常规配置中设置了UseIndividualRaidChecks时才会使用此选项 | 1.3 |
| RaidChance | 浮点数 | 0 | 75 | 每次检查突袭运行的几率。0使用游戏默认值（20%）。仅当在常规配置中设置了UseIndividualRaidChecks时才会使用此选项 | 1.3 |
| ConditionWorldAgeDaysMin | 浮点数 | 0 | 10 | 世界游戏日的最小数量，以便突袭可能发生 | 1.3 |
| ConditionWorldAgeDaysMax | 浮点数 | 0 | 100 | 世界游戏日的最大数量，以便突袭可能发生。0表示没有限制 | 1.3 |
| ConditionDistanceToCenterMin | 浮点数 | 0 | 1000 | 触发突袭的最小中心距离 | 1.3 |
| ConditionDistanceToCenterMax | 浮点数 | 0 | 2000 | 触发突袭的最大中心距离。0表示无限制 | 1.3 |
| ConditionMinPlayersNearby | 整数 | 0 | 5 | 触发突袭的区域内的最小玩家数 | 1.5 |
| ConditionMaxPlayersNearby | 整数 | 0 | 3 | 触发突袭的区域内的最大玩家数。0表示无限制 | 1.5 |
| ConditionMinPlayersOnline | 整数 | 0 | 10 | 触发突袭的在线最小玩家数（仅限多人游戏，单人游戏中忽略） | 1.5 |
| ConditionMaxPlayersOnline | 整数 | 0 | 2 | 触发突袭的在线最大玩家数。0表示无限制（仅限多人游戏，单人游戏中忽略） | 1.5 |
| ConditionAltitudeMin | 浮点数 | -1000 | 5 | 触发突袭的最小高度（与水面的距离）。当在专用服务器上时，高度会有点偏差 | 1.5 |
| ConditionAltitudeMax | 浮点数 | 1000 | 50 | 触发突袭的最大高度（与水面的距离）。当在专用服务器上时，高度会有点偏差 | 1.5 |
| ConditionEnvironment | 字符串 | | Clear, Thunderstorm | 启用突袭的环境列表。在专用服务器上计算要比较的环境，所以可能有些偏差。留空表示无需求 | 1.5 |
| ConditionMustBeNearPrefab | 字符串 | | FineWood, Blueberries | 当附近有时，启用突袭的预制名称列表。列表中的一个
预制物必须附近。留空表示没有要求 | 1.6 |
| ConditionMustBeNearPrefabDistance | 整数 | 100 | 50 | 用于 ConditionMustBeNearPrefab 的突袭中心半径 | 1.6 |
| ConditionMustBeNearAllPrefabs | 字符串 | | FineWood, Blueberries | 当所有预制物都附近时，启用突袭的预制名称列表。如果列表中的任何预制物不在附近，突袭将不会启动。留空表示没有要求 | 1.6 |
| ConditionMustBeNearAllPrefabsDistance | 整数 | 100 | 25 | 用于 ConditionMustBeNearAllPrefabs 的突袭中心半径 | 1.6 |
| ConditionMustNotBeNearPrefab | 字符串 | | piece_workbench, FineWood | 当附近没有时，禁用突袭的预制名称列表。列表中的任何预制物都不应该附近。留空表示没有要求 | 1.6 |
| ConditionMustNotBeNearPrefabDistance | 整数 | 100 | 37 | 用于 ConditionMustNotBeNearPrefab 的突袭中心半径 | 1.6 |
| OnStopStartRaid | 字符串 | | foresttrolls | 当此事件结束时，在相同位置启动一个新的突袭，具有指定的名称。注意，这将忽略其他情况下对该突袭的所有要求。这用于链接突袭 | 1.6 |
| ConditionLocation | 字符串 | | Runestone_Boars, StartTemple | 启用此突袭的位置列表 |
| ConditionPlayerMustHaveAnyOfPlayerKeys | 字符串 | | defeated_bonemass, defeated_gdking | （由世界修饰符启用）用于基于玩家的突袭的玩家特定键列表，玩家必须拥有其中至少一个。如果空或者从 ConditionPlayerMustKnowAnyOfItems 中找到了必需的已知物品，则被忽略 | 1.7.9 |
| ConditionPlayerMustNotHaveAnyOfPlayerKeys | 字符串 | | defeated_bonemass, defeated_gdking | （由世界修饰符启用）用于基于玩家的突袭的玩家特定键列表，玩家不能拥有列表中的任何一个。如果为空则忽略 | 1.7.9 |
| ConditionPlayerMustKnowAnyOfItems | 字符串 | | DragonTear, PickaxeIron | （由世界修饰符启用）用于基于玩家的突袭的玩家已知物品列表，玩家必须知道其中至少一个。如果为空则忽略 | 1.7.9 |
| ConditionPlayerMustNotKnowAnyOfItems | 字符串 | | DragonTear, PickaxeIron | （由世界修饰符启用）用于基于玩家的突袭的玩家已知物品列表，玩家不能知道列表中的任何一个。如果为空则忽略 | 1.7.9 |


## 突袭生成选项

用于突袭期间应该生成什么的选项。与 [突袭选项](#Raid-Options) 一样，所有设置都是 __可选的__。

| 设置 | 类型 | 默认值 | 示例 | 描述 |
| ------- | ---- | ------- | ------- | ----------- |
| Name | 字符串 | DeerALot | Draugr Party Time | 生成配置名称 |
| Enabled | 布尔值 | true | false | 启用/禁用此条目 |
| PrefabName | 字符串 | Deer | Draugr | 要生成的实体的预制名称。这可以是任何预制 |
| MaxSpawned | 整数 | 1 | 5 | 当地环境中生成的预制的最大数量 |
| SpawnInterval | 浮点数 | 1 | 20 | 新生成检查之间的秒数 |
| SpawnChancePerInterval | 整数 | 100 | 25 | 每个间隔生成新波的几率（0到100） |
| SpawnDistance | 浮点数 | 0 | 10 | 为了此模板生成，在此距离内不能有相同预制物的其他生成 |
| SpawnRadiusMin | 浮点数 | 40 | 120 | 从玩家生成的最小距离。0默认为40 |
| SpawnRadiusMax | 浮点数 | 80 | 200 | 从玩家生成的最大距离。0默认为80 |
| GroupSizeMin | 整数 | 1 | 5 | 一次生成的最小数量。组生成 |
| GroupSizeMax | 整数 | 1 | 5 | 一次生成的最大数量。组生成 |
| SpawnAtNight | 布尔值 | true | false | 可以在夜间生成 |
| SpawnAtDay | 布尔值 | true | false | 切换在白天生成。如果为假，也会导致白天的生物消失 |
| HuntPlayer | 布尔值 | true | Does what it says. Will not work for all mobs, Deer will ignore it | 进行狩猎行为。不适用于所有怪物，鹿会忽略它 |
| GroundOffset | 浮点数 | 0.5 | 20 | 生成的地面偏移量。负数表示在地面以下，数字越高，越进入天空 |
| MinLevel | 整数 | 1 | 3 | 生成的最小等级（2 是一星） |
| MaxLevel | 整数 | 1 | 15 | 生成的最大等级（2 是一星） |
| RequiredGlobalKey | 字符串 | | defeated_bonemass | 生成所需的全局键。留空表示没有要求。 |
| RequiredNotGlobalKey | 字符串 | | defeated_bonemass, KilledTroll | 禁用生成的全局键 |
| RequiredEnvironments | 字符串 | Misty, Thunderstorm | 启用生成的环境列表。留空表示没有要求。 |
| GroupRadius | 浮点数 | 3 | 15 | 组内生成的圆的大小。在 SpawnRadiusMin 和 SpawnRadiusMax 之间选择一个点作为此圆的中心 |
| AltitudeMin | 浮点数 | -1000 | 5 | 生成所需的最小海拔（距水面的距离） |
| AltitudeMax | 浮点数 | 1000 | 100 | 生成所需的最大海拔（距水面的距离） |
| TerrainTiltMin | 浮点数 | 0 | 120 | 生成所需的地形最小倾斜度 |
| TerrainTiltMax | 浮点数 | 35 | 45 | 生成所需的地形最大倾斜度 |
| InForest | 布尔值 | true | false | 在森林中生成的开关 |
| OutsideForest | 布尔值 | true | false | 在森林外生成的开关 |
| OceanDepthMin | 浮点数 | 0 | | 生成所需的最小海洋深度。如果最小 == 最大，则忽略 |
| OceanDepthMax | 浮点数 | 0 | | 生成所需的最大海洋深度。如果最小 == 最大，则忽略 |
| Faction | 字符串 | | ForestMonsters | 为生物设置单一自定义派系。如果设置，将覆盖突袭的派系设置。 |
| ConditionDistanceToCenterMin| 浮点数 | 0 | 1000 | 实体生成到地图中心的最小距离 |
| ConditionDistanceToCenterMax | 浮点数 | 0 | 5000 | 实体生成到地图中心的最大距离。0表示无限制 |
| ConditionWorldAgeDaysMin | 浮点数 | 0 | 10 | 实体生成所需的最小世界游戏日 |
| ConditionWorldAgeDaysMax | 浮点数 | 0 | 50 | 实体生成所需的最大世界游戏日。0表示没有最大值 |
| DistanceToTriggerPlayerConditions | 整数 | 100 | 200 | 玩家到生成器的距离，用于玩家基于检查的条件，如 ConditionNearbyPlayersCarryValue |
| ConditionNearbyPlayersCarryValue | 整数 | 0 | 25 | 检查附近玩家的库存中的组合价值是否高于此条件。例如，如果设置为 100，则只有当附近玩家的价值总和超过 100 时，条目才会激活 |
| ConditionNearbyPlayerCarriesItem | 字符串 | | IronScrap, DragonEgg | 检查附近玩家的库存中是否有列出的物品预制名称 |
| ConditionNearbyPlayersNoiseThreshold | 浮点数 | 0 | 80 | 检查是否有任何附近玩家发出的噪音达到或超过阈值 |

