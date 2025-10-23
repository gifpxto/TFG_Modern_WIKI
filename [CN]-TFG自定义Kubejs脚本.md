# 启动脚本
## 通用信息
* 其他 KubeJS 绑定器仍可与这些方法配合使用，例如 `.tagBlock()`
* 除非另有说明，所有新方法都可以接受基于方向的方块状态 JSON，使其能够围绕 Y 轴旋转。示例如下。

基于方向的方块状态 JSON 示例：
```json
{
  "variants": {
    "facing=east": {
      "model": "tfg:block/test",
      "y": 270
    },
    "facing=north": {
      "model": "tfg:block/test",
      "y": 180
    },
    "facing=south": {
      "model": "tfg:block/test"
    },
    "facing=west": {
      "model": "tfg:block/test",
      "y": 90
    }
  }
}
```

***
***
***

## 粒子发射器方块

有两种方法可用于创建粒子发射方块：`tfg:particle_emitter_decoration` 和 `tfg:particle_emitter`。创建 `particle_emitter_decoration` 会生成一个属性类似于草方块的方块——具有随机偏移、较小的碰撞箱、canSurvive 条件等。创建 `particle_emitter` 则会创建一个普通的 Minecraft 方块。

### 方法
```js
	event.create(string name, 'tfg:particle_emitter_decoration') // 或者 'tfg:particle_emitter'
		.particleOffset(double x, double y, double z)        // 确定粒子生成的偏移范围. (默认: 0.25, 1.0, 0.25)
		.particleVelocity(double x, double y, double z)      // 确定粒子的速度. (默认: 0.0, 0.07, 0.0)
		.particle(string simpleParticleType)                 // 确定粒子类型
		.dustColor(float r, float g, float b, float scale)   // 可选。如果粒子类型为 'minecraft:dust'，则分配颜色和缩放比例. (浮点数，范围 0.0 到 1.0)
		.particleCount(int)                                  // 确定每 tick 生成的粒子数量. (默认: 1)
		.particleForced(boolean)                             // 确定粒子是否在远距离可见. (默认: false)
```
### 示例
```js
StartupEvents.registry('block', event => {
	event.create('tfg:test', 'tfg:particle_emitter_decoration')		
		.particleOffset(0.3, 2, 0.3)                        //x, y, z
		.particleVelocity(0, 0.1, 0)                        //x, y, z
		.particle('minecraft:dust')
		.dustColor(0.0, 1.0, 0.2, 1.5)                      //r, g, b, scale
		.particleCount(6)
		.particleForced(true)
})

```
以上示例将创建一个装饰方块，在该方块上方生成绿色的 `minecraft:dust` 粒子。
![particle_emitter_decoration_example](https://github.com/user-attachments/assets/82e6671e-acc6-4373-abfd-e4a4a03e1bc2)
注意事项：
* 强制显示粒子将使它们在远距离出现，但如果玩家不在范围内则不会生成。
* 所有绑定器都是可选的，构建器方法已预设默认值。
* Minecraft 中的粒子根据其各自的自定义硬编码物理行为运行。粒子可能不会按您预期的方式生成。

***
***
***


## 装饰性植物方块
我们有几种类型的装饰性植物。

基础的 `tfg:decorative_plant` 将创建一个具有典型植物方块属性的方块，如随机偏移、瞬间破坏、无法在不受支持的面上放置以及较小的碰撞箱。默认情况下，构建器会自动为使用刀、锄头和镰刀收获植物创建战利品表。如果您想用其他物品替换此物品，请使用 `lootItem()` 方法，这意味着您只能使用剪刀拾取"原始"方块。它还支持使用水、海水、泉水和火星水进行浸泡。（可以通过 Core 添加更多流体）

`tfg:tall_decorative_plant` 功能相同，但作为一个 N 格高的植物。使用 `height()` 方法设置高方块的最大高度，最高为 5。

`tfg:floating_decorative_plant` 继承自基础植物方块，专为漂浮在水上的植物设计，如睡莲。它有一个布尔型 `xz_offset()` 方法（默认为 `true`），用于控制此方块是否应具有随机 XZ 偏移，适用于藻类等。

`tfg:attached_decorative_plant` 继承自基础植物方块，用于附着在其他方块上的植物，如 TFC 的树舌灵芝。它只会附着在具有 `tfg:decorative_plant_attachable` 标签的方块上。它还有一个 `allowVertical()` 布尔方法（默认为 `false`），允许在方块的顶部和底部放置。

### 方法
```js
event.create(string name, 'tfg:decorative_plant')      // 默认碰撞箱大小 (3, 0, 3, 13, 7, 13)
```
```js
event.create(string name, 'tfg:tall_decorative_plant') // 默认碰撞箱大小 (2, 0, 2, 14, 16, 14)
```

### 示例
```js
StartupEvents.registry('block', event => {
	event.create('tfg:test', 'tfg:decorative_plant')
		.soundType('nether_wart')        
		.tagItem('tfg:venus_plants')
		.box(3, 0, 3, 13, 14, 13)
})
```
```js
StartupEvents.registry('block', event => {
	event.create('tfg:test', 'tfg:tall_decorative_plant')
		.soundType('nether_wart')
		.tagItem('tfg:venus_plants')
		.lightLevel(0.4)
		.renderType('translucent')
		.height(3) // 默认为 2
})
```

您还需要为 `tall_decorative_plant` 提供一个方块状态文件，如下所示：

它需要为从 0 到 4 的所有可能高度提供状态，即使有些未使用！否则会出现日志垃圾信息。
```json
{
  "variants": {
    "height=0": {
      "model": "tfg:block/test_bottom"
    },
    "height=1": {
      "model": "tfg:block/test_top"
    },
    "height=2": {
      "model": ""
    },
    "height=3": {
      "model": ""
    },
    "height=4": {
      "model": ""
    }
  }
}
```
`tfg:decorative_plant`示例：
![decorative_plant_example](https://github.com/user-attachments/assets/dea8d5e2-e1f0-4c85-8600-17d6528b655d)
`tfg:tall_decorative_plant`示例：
![double_decorative_plant_example](https://github.com/user-attachments/assets/56c6b828-e726-43c8-86eb-600af1830e22)
注意事项：
* 高装饰性方块目前不支持基于方向的方块状态。

## 高装饰性植物配置特性
为了帮助放置高装饰性植物，有一个 `tfg:tall_decorative_plant` 配置特性。您可以这样使用它：
```java
	"type": "tfg:tall_decorative_plant",
	"config": {
		"block": "betterend:lanceleaf",
		"plantHeight": 5,
		"minHeight": 4,
		"maxHeight": 7,
		"middle": 2
	}
```
* `block` 指定要使用的方块 ID。这必须是一个 `tfg:tall_decorative_plant` 方块。
* `plantHeight` 是要使用的植物的"正常"高度，应与方块构建器中的 `height()` 方法相同。
* `minHeight` 是您希望放置的植物的最小高度。最小可为 `plantHeight - 1`。
* `maxHeight` 是可以放置的植物的最大高度。放置器将在这两个值之间随机选择一个数字作为植物的高度（包含两端）。
* `middle` 是要重复（对于较高的植物）或省略（对于较矮的植物）的方块状态 ID

例如，使用上述配置，您将得到像 [0, 1, 3, 4] 或 [0, 1, 2, 2, 2, 3, 4] 这样的植物。

放置器还会为您处理浸水。

![Tall plant feature](https://github.com/user-attachments/assets/52882c45-d2de-4061-b60b-187905fddeea)

***
***
***