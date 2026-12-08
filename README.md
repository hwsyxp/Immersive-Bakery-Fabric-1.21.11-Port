# 沉浸式烘焙坊（Immersive Bakery）· Fabric 1.21.11 移植

原作者为 gengyoubo。本仓库提供 Java 21 的 Fabric 移植实验版、完整移植源码和校验值。已适配面包工作柜、搅拌机、咖啡壶、窑炉、披萨与自定义蛋糕，以及相应的物品数据、配方、模型和交互。

## 安装与核验

在 Minecraft 1.21.11 实例中使用 Fabric Loader 0.20.1、Fabric API 0.141.6、Bakeries 1.1.0 的 1.21.11 移植版和 Diegesis 1.0.0-beta.22，再将本仓库根目录的沉浸式烘焙坊 JAR 放入 mods。下载后可按 SHA256SUMS 核对文件。[Bakeries 依赖](https://github.com/hwsyxp/Bakeries-Fabric-1.21.11-Port)

180 份 Java 源码已完整编译。生产 JAR 中有 269 个 class。隔离环境中已调用公共与客户端注册入口，将 25 个 Mixin 应用于 18 个目标类，载入 19 种蛋糕部件，并验证 30 份配方的解码、编码与再次解码。游戏内画面、多人同步与存档兼容仍待实机验收。

## 原作与署名

- Immersive Bakery 源于 gengyoubo。移植参考两个固定提交，项目发行页标明 MIT。[基线](https://github.com/gengyoubo/ImmersiveBakery/tree/dab4e22c9e675f2852a19a88e1fd1f82f797c3ef) · [补充源码](https://github.com/gengyoubo/ImmersiveBakery/tree/87f644b6c280581565dbfd2e8266fdffb8b718ca) · [发行许可](https://www.curseforge.com/minecraft/mc-mods/immersive-bakery/license)
- 部分机器、食物、模型、贴图和配方源于 Bakeries Production Team。代码采用 BSD-3-Clause，素材及其改编采用 CC BY-NC-SA 4.0。移植修改了注册、模型定义、配方格式和部分材质引用。[Bakeries 源码](https://github.com/Renyigesai/bakery/tree/7104a309897a130633014910703f515a8f3c5050) · [素材许可](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- 搅拌机配方书的三张贴图及库存填充逻辑源于 Pocky 的 Hands-On Delight，使用 MIT 许可。文件级署名保存在源码及 JAR 的 META-INF/licenses 下。[Hands-On Delight](https://github.com/Pocky-l/handson-delight)
