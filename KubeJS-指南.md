## 概述

PoopSky Mod 提供了与 KubeJS 的深度集成功能，允许玩家通过 JavaScript 脚本自定义苍蝇品种和配方。

本指南将介绍：

- 如何使用 KubeJS 注册自定义 `FlyType`
- 如何自动生成苍蝇物品模型
- 如何使用 `event.recipes.poopsky.*()` 添加 PoopSky 自定义配方

## 文件位置

使用 `.js` 扩展名的 JavaScript 文件。

在您的 KubeJS 实例中：

- `FlyType` 注册建议放在：`kubejs/startup_scripts/`
- 自定义配方建议放在：`kubejs/server_scripts/`

## 自定义 FlyType

PoopSky 的 `FlyType` 不是 Minecraft Registry，而是由 `FlyTypeManager` 管理的苍蝇品种列表。

因此注册方式不是 `StartupEvents.registry('item', ...)`，而是使用 PoopSky 提供的 KubeJS 绑定：

```javascript
PoopSkyFlyType.register('ruby')
```

注册后会自动：

- 加入 `FlyTypeManager`
- 加入 PoopSky 创造模式生物分组
- 自动生成 `fly_<id>.json` 物品模型
- 自动生成 `fly_type.poopsky.<id>` 翻译

## 可用配置方法

| 方法名 | 参数 | 必须 | 描述 | 默认值 |
|--------|------|------|------|--------|
| `.texture()` | 资源路径，例如 `'minecraft:item/ruby'` | ❌ | 设置苍蝇物品模型贴图 | `poopsky:item/fly_<id>` |
| `.name()` | 字符串 | ❌ | 设置苍蝇显示名称 | 自动从 ID 生成 |
| `.flyBarrel()` | 物品 ID，可选数量 | ❌ | 添加苍蝇桶产出配方 | 无 |
| `.breeding()` | 两个父本品种，可选概率 | ❌ | 添加繁育箱变异配方 | `0.2` |

### 基础自定义 FlyType

```javascript
PoopSkyFlyType.register('ruby')
    .texture('minecraft:item/ruby')
    .name('Ruby Fly')
```

如果使用默认贴图路径 `poopsky:item/fly_<id>`，可以把贴图放在：

```text
kubejs/assets/poopsky/textures/item/fly_ruby.png
```

### 同时添加苍蝇桶配方

```javascript
PoopSkyFlyType.register('ruby')
    .texture('minecraft:item/ruby')
    .name('Ruby Fly')
    .flyBarrel('minecraft:ruby', 2)
```

含义：`ruby` 苍蝇放入苍蝇桶后，产出 `2` 个红宝石。

### 同时添加繁育配方

```javascript
PoopSkyFlyType.register('ruby')
    .name('Ruby Fly')
    .breeding('red', 'blue', 0.35)
```

含义：`red + blue` 有 `35%` 概率变异成当前注册的 `ruby`。

不填写概率时，默认概率为 `20%`：

```javascript
PoopSkyFlyType.register('ruby')
    .breeding('red', 'blue')
```

### 完整示例

```javascript
PoopSkyFlyType.register('ruby')
    .texture('minecraft:item/ruby')
    .name('Ruby Fly')
    .flyBarrel('minecraft:ruby', 2)
    .breeding('red', 'blue', 0.35)
    .breeding('white', 'red', 0.5)
```

## 自定义配方

PoopSky 为 KubeJS 注册了 `poopsky` 配方命名空间。

所有配方通过以下格式添加：

```javascript
ServerEvents.recipes(event => {
    event.recipes.poopsky.xxx()
})
```

### Sieve

筛网配方：

```javascript
event.recipes.poopsky.sieve(
    'minecraft:gravel',
    [
        { item: 'minecraft:iron_ingot', chance: 0.5 },
        { item: 'minecraft:flint', chance: 0.25 }
    ],
    100
)
```

第三个参数 `processingTime` 可省略，默认 `200`。

### FlyBarrel

苍蝇桶配方：

```javascript
event.recipes.poopsky.flyBarrel(
    'red',
    Item.of('minecraft:redstone', 2)
)
```

第一个参数是苍蝇品种 ID，第二个参数是产出物品。

### BreedingChest

繁育箱配方：

```javascript
event.recipes.poopsky.breedingChest(
    'red',
    'blue',
    'purple',
    0.2
)
```

最后一个参数概率可省略，默认 `0.2`。

### PopExplosion

PoopTNT 爆炸转化配方：

```javascript
event.recipes.poopsky.popExplosion(
    'minecraft:cobblestone',
    'minecraft:gravel',
    1
)
```

输出可以是方块，也可以是物品。

### AnalPressing

肛气冲压转化配方：

```javascript
event.recipes.poopsky.analPressing(
    'minecraft:poop',
    'minecraft:stone',
    'minecraft:cobblestone',
    1
)
```

参数顺序为：`input`、`output`、`replaceTarget`、`radius`。

### Compooper

堆肥配方：

```javascript
event.recipes.poopsky.compooper(
    'water',
    'minecraft:stone',
    'minecraft:cobblestone'
)
```

参数顺序为：`fluidType`、`input`、`output`。

## 完整示例

```javascript
ServerEvents.recipes(event => {
    event.recipes.poopsky.sieve(
        'minecraft:gravel',
        [
            { item: 'minecraft:iron_ingot', chance: 0.5 }
        ],
        100
    )

    event.recipes.poopsky.flyBarrel(
        'red',
        Item.of('minecraft:redstone', 2)
    )

    event.recipes.poopsky.breedingChest(
        'red',
        'blue',
        'purple',
        0.2
    )

    event.recipes.poopsky.popExplosion(
        'minecraft:cobblestone',
        'minecraft:gravel',
        1
    )

    event.recipes.poopsky.analPressing(
        'minecraft:poop',
        'minecraft:stone',
        'minecraft:cobblestone',
        1
    )

    event.recipes.poopsky.compooper(
        'water',
        'minecraft:stone',
        'minecraft:cobblestone'
    )
})
```

## 注意事项

- `FlyType` 注册属于启动阶段数据，修改后建议重启游戏或服务端。
- 配方脚本属于服务端脚本，可通过 KubeJS 的 `/reload` 流程测试。
- `toilet_shaped` 当前未提供 `event.recipes.poopsky` 兼容。
- 自定义 FlyType 不需要额外添加装备标签；它注册后会自动进入创造模式、苍蝇桶和繁育箱逻辑。
- 如果注册的 ID 已经存在于内置 `FlyType` 中，会直接报错，请使用新的 ID。
