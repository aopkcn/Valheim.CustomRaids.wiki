一般配置包括一般mod控件、整体事件系统更改和调试选项。
``` INI
[General]

## 从补充文件加载袭击配置。
## 例如，custom_raid.supplemental.my_raid.cfg 将在加载时包含在内。
LoadSupplementalRaids = true

## 生成预定义的补充袭击。生成的袭击默认禁用。
GeneratePresetRaids = true

## 禁用袭击配置的自动更新和保存。
## 这意味着不会添加注释或缺少的选项，但是……允许您保持紧凑。
## 注意：这也会对加载时间产生巨大影响。
StopTouchingMyConfigs = false

## 服务器选项。如果启用，当没有玩家在线时暂停事件计时器。
## 这意味着如果所有人在登出前一分钟发生了袭击，而每个人在一个小时后都登入，游戏将认为上次袭击是在登录前一分钟发生的。
PauseEventTimersWhileOffline = true

[EventSystem]

## 如果启用，删除所有现有的袭击，只允许配置的。仅删除非随机事件，保留首领事件不变。
RemoveAllExistingRaids = false

## 启用/禁用当事件名称匹配时覆盖现有事件。
OverrideExisting = true

## 检查新袭击之间的频率。值以分钟为单位。
EventCheckInterval = 46

## 每次检查间隔触发袭击的机率。100 是 100%。
EventTriggerChance = 20

[IndividualRaids]

## 如果启用，Custom Raids 将彻底改变检查袭击的方式。
## 这允许为每个袭击设置单独的频率和机会。
UseIndividualRaidChecks = false

## 如果彻底改变袭击的方式已启用，则确保每次袭击之间至少间隔的分钟数。
MinimumTimeBetweenRaids = 46

[Debug]

## 启用调试日志记录。
DebugOn = false

## 启用跟踪日志记录。注意，这会生成大量日志条目。
TraceLogging = false

## 如果启用，扫描现有的袭击事件数据，并写入文件。
WriteDefaultEventDataToDisk = false

## 如果启用，应用配置后将袭击事件数据转储到文件。
WritePostChangeEventDataToDisk = false

## 如果启用，扫描现有的环境（天气）数据，并写入文件。
WriteEnvironmentDataToDisk = false

## 如果启用，扫描现有的全局键，并写入文件。
WriteGlobalKeyDataToDisk = false

## 如果启用，扫描现有的位置（即兴趣点）并写入文件。
WriteLocationsToDisk = false

## 要写入的文件夹路径。根文件夹是 BepInEx。
DebugFileFolder = Debug
```