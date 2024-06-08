Custom Raids 使用两种不同类型的配置文件。

- `custom_raids.cfg`
	- 通用配置包括通用 mod 控制、整体事件系统更改和调试选项。
- `custom_raids.raids.cfg`
	- 添加袭击配置的主文件。
	- 此文件故意为空。

配置在进入世界/启动服务器时加载。

所有配置都放置在默认的 BepInEx 配置文件夹中，并在启动游戏时生成。

此外，可以将袭击添加到单独的“补充”文件中，以便更容易地进行分离和管理。
补充文件必须按以下模式命名：

`custom_raids.supplemental.*.cfg`

例如：

`custom_raids.supplemental.my_custom_raids.cfg`

此外，补充袭击文件可以放置在任何子文件夹中，只要它们位于 bepinex/config 文件夹的某个地方。

## 配置技巧

袭击事件通常有点“古怪”，因此我建议在测试时利用“RemoveAllExistingRaids”和控制台。
只启用您自己的更改，并使用控制台命令“randomevent”和“stopevent”来测试。

此外，生成时似乎也非常不一致，这意味着使用相同的间隔设置，有时会在短时间内触发一堆波次触发器，有时则需要很长时间。

还很重要的是要了解袭击是如何开始和运行的。

关于 prefab 的一个相当全面的指南可以在 [这里](https://gist.github.com/Sonata26/e2b85d53e125fb40081b18e2aee6d584) 找到。

请参阅 [Valheim Wiki - 事件系统](https://github.com/Valheim-Modding/Wiki/wiki/Valheim-Event-System) 以获取有关袭击配置及其工作原理的更多详细信息。
