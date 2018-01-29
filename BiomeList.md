# 生物群系列表

#### 生物群系列表定义了所有生物群系，主要定义温度、降水这两个值。

##### ` Biome.json `定义所有生物群系。

关于` 生物群系 `更多信息详见：[[Wiki-Biome]](https://minecraft-zh.gamepedia.com/Biome)

***

### Biome.json
```
┏┤ (Compound) Root : 根标签.
┖───┬┤ (Compound) A Biome : 一个生物群系的名称.
    ├────┤ (Double) Temperature : 生物群系温度值.
    └────┤ (Double) Rainfall : 生物群系降水值.
```