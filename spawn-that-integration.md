# Spawn That!

使用 [Spawn That](https://valheim.thunderstore.io/package/ASharpPen/Spawn_That/) 时的附加选项。
通过添加另一个部分来设置 Spawn That 选项，如：

```INI
[你的突袭名称.Index.SpawnThat]
```

## 示例

```INI
[MyRaid]
Name=MyRaid

[MyRaid.0]
PrefabName=Greyling

[MyRaid.0.SpawnThat]
SetTryDespawnOnAlert=true
```

## 配置选项

| 设置 | 类型 | 默认值 | 示例 | 描述 |
| --- | --- | --- | --- | --- |
| TemplateId | 字符串 | | 12345_MyId | 用于跨模组识别此配置生成的生物的技术设置。设置一个自定义标识符，将分配给生成的生物的 ZDO 作为 'ZDO.Set("spawn_template_id", TemplateIdentifier)' |
| SetRelentless | 布尔值 | false | true | 当为 true 时，强制生物 AI 总是处于警戒状态 |
| SetTryDespawnOnAlert | 布尔值 | false | true | 当为 true 时，生物会在警戒时试图逃跑并消失 |
```
