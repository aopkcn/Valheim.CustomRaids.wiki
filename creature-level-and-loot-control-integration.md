# 生物等级和战利品控制

额外选项适用于 [Creature Level and Loot Control](https://www.nexusmods.com/valheim/mods/495)。
有关选项的更深入文档，请参阅 mod 网页。

CLLC 选项可以通过添加另一个部分到期望更改的袭击生物来设置，如下所示：

[YourRaidName.Index.CreatureLevelAndLootControl] <!-- CLLC 选项 -->

## 示例

[MyRaid]
Name=MyRaid

[MyRaid.0]
PrefabName=Troll

[MyRaid.0.CreatureLevelAndLootControl] <!-- CLLC 配置示例 -->
SetInfusion=Fire

## 配置选项

| 设置 | 类型 | 默认值 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| ConditionWorldLevelMin | int | -1 | 2 | 触发生成的最小 CLLC 世界等级。负值禁用此条件 |
| ConditionWorldLevelMax | int | -1 | 4 | 触发生成的最大 CLLC 世界等级。负值禁用此条件 |
| SetInfusion | string | | Fire | 将指定的注入应用于生成的生物。如果为空，则忽略 |
| SetExtraEffect | string | | Armored | 将指定的效果应用于生成的生物。如果为空，则忽略 |
| SetBossAffix | string | | Mending | 将指定的首领词缀应用于生成的首领。如果为空，则忽略 |
| UseDefaultLevels | bool | false | true | 使用默认的 LevelMin 和 LevelMax 进行级别分配，忽略通常的 CLLC 级别控制 |

## 领域选项

### 首领词缀
- None <!-- 无 -->
- Reflective <!-- 反射性 -->
- Shielded <!-- 护盾 -->
- Mending <!-- 治愈 -->
- Summoner <!-- 召唤者 -->
- Elementalist <!-- 元素使 -->
- Enraged <!-- 愤怒 -->
- Twin <!-- 双胞胎 -->

### 额外效果
- None <!-- 无 -->
- Aggressive <!-- 侵略性 -->
- Quick <!-- 快速 -->
- Regenerating <!-- 再生 -->
- Curious <!-- 好奇 -->
- Splitting <!-- 分裂 -->
- Armored <!-- 装甲 -->

### 注入
- None <!-- 无 -->
- Lightning <!-- 闪电 -->
- Fire <!-- 火焰 -->
- Frost <!-- 冰霜 -->
- Poison <!-- 毒素 -->
- Chaos <!-- 混乱 -->
- Spirit <!-- 精神 -->
