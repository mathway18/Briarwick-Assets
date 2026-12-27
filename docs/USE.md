# 下载和导入 · Using the library

[返回图录](../README.md)　 ·　[下载完整版](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.1/Briarwick-Full-v1.0.1.zip)　 ·　[版本说明](https://github.com/mathway18/Briarwick-Assets/releases/tag/v1.0.1)　 ·　[编号表](../data/assets.csv)

**整库使用**　下载 [Briarwick-Full-v1.0.1.zip](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.1/Briarwick-Full-v1.0.1.zip)，解压后用桌面浏览器打开 `Briarwick/index.html`。模型、渲染预览、全部贴图和动画都在里面。请勿在压缩包内部直接打开网页。

**按分类使用**

1. 在对应分类的图册里选资产。记下编号和英文标识。分类压缩包内包含该组的源文件、游戏网格、可用的碰撞代理与逐件索引。
2. 按用途取一份共用资源。游戏项目取 [00_Game_Maps.zip](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.0/00_Game_Maps.zip)，Blender 编辑取 [00_Blender_Maps.zip](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.0/00_Blender_Maps.zip)。只需下载一次。
3. 把分类包和共用资源包解压到同一个空目录，让各包的 `Briarwick/` 文件夹合并。所有包内的同名许可和出处文件内容相同。使用默认的“解压到压缩包同名目录”时，请把解压出的各个 `Briarwick/` 合并到一起。
4. 需要带骨骼和动作的雏鸡、母鸡、公鸡时，单独下载 [22_Flock_Animated.zip](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.0/22_Flock_Animated.zip)，里面的 GLB 和工程已嵌入贴图。三者分别有 30、31、30 个动作条目，另附 Clips 事件数据。

## 打开 500 号紫水晶洞

解压 [20_Minerals.zip](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.0/20_Minerals.zip) 和所需的共用包后，目录应类似下图。

```text
Briarwick/
  Village/Assets/VioletVug.blend
  Village/Surfaces/
  Textures/
  Art/PBR/
  Game/Shared/
    LOD0/VioletVug.gltf
    LOD0/VioletVug.bin
    LOD1/
    LOD2/
    Maps/
  Game/Colliders/VioletVug.glb
  Index/500_VioletVug.json
```

- **编辑**请用 Blender 4.5 或兼容版本打开 .blend。新批次默认显示近景，其他档位放在隐藏集合。若移动单件，请先在 Blender 中执行“文件 → 外部数据 → 打包资源”，另存副本。
- **游戏**请导入相应档位的 .gltf，并保留同名 .bin 与相邻的 Maps 文件夹。1 单位为 1 米，Blender 采用 Z 向上，glTF 采用 Y 向上。引擎材质需读取 COLOR_0，保留切线、透明裁切、双面材质及适用的透射。共享材质和顶点遮蔽按资产使用。
- **分级**所有编号均有 LOD0 和 LOD1。001、119、120、121、127、128 和 335–534 另有 LOD2。切换距离、植被风动、地面贴合、遮挡剔除和纹理压缩需根据实际引擎配置。
- **碰撞**有单独代理的物件放在 Game/Colliders 下，节点名以 UCX_ 开头。它们是粗略凸体，使用前要检查角色通行和可拾取范围。小件与多数植被不需要阻挡。
- **版本**指向 `Game/Shared/Articulated` 的额外文件为轮轴可动版本。动画家禽使用新的骨架，请使用 22 包内各自的动作和蒙皮。
- **验证范围**已在本地做格式、文件依赖、网格、源文件回读及渲染检查。项目没有指定目标引擎、硬件或性能预算，没有在 Unity 或 Unreal 中做帧率认证。透明裁切、玻璃透射和自发光的表现会随导入器和灯光设置变化。

## English quick start

The [full library](https://github.com/mathway18/Briarwick-Assets/releases/download/v1.0.1/Briarwick-Full-v1.0.1.zip) includes an offline gallery and all assets. After extraction, open Briarwick/index.html. For a smaller download, choose a numbered category pack. Extract it and either **00_Game_Maps.zip** for glTF or **00_Blender_Maps.zip** for Blender into the same directory. Merge their Briarwick folders. Keep the relative paths intact. Each English key identifies matching .blend, .gltf and .bin files. The animated flock in pack 22 works independently. All dimensions are metric. Configure LOD distances, vertex colour, alpha mask and two-sided shading in your own engine.

[许可与署名](../LICENSE.md)　 ·　[资源来源](../CREDITS.md)
