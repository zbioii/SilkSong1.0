# SilkSong1.0 · 小型 2D 游戏引擎

**本科毕业设计**　/　C++17　/　EasyX　/　Windows

我用 C++ 写了一个小型 2D 引擎，并用横版动作游戏检验它。引擎管理场景、组件、碰撞和计时器。游戏层决定一次攻击从哪一帧开始、打中谁，以及角色该不该反弹。

[引擎源码](SilkSong/Source/Engine)　·　[玩法源码](SilkSong/Source/Project)　·　[Visual Studio 工程](SilkSong.sln)　·　[回到主页](https://github.com/zbioii)

## 一次下劈，从生成到回收

角色下劈时，剑还没落下就判定命中，手感会很奇怪。这里把攻击框 `AttackBox` 的**存在时间**和**生效时间**分开处理。

![攻击框刚创建时不检测碰撞，30 ms 后开启重叠检测，80 ms 后请求销毁](docs/attack-window.svg)

图中是[两个计时器的配置值](SilkSong/Source/Project/AttackBox.cpp#L14-L27)。引擎在更新时检查计时器，实际回调取决于帧时序。

| 步骤 | 引擎与玩法如何配合 |
| --- | --- |
| 生成 | [玩家动画事件](SilkSong/Source/Project/Player.cpp#L181-L187)创建攻击框，挂到角色身上，再设置下劈方向。 |
| 检测 | [碰撞组件](SilkSong/Source/Engine/Components/Collider.cpp#L147-L176)检查双方的碰撞层、已有重叠记录和几何相交。新重叠才触发开始事件。 |
| 命中 | [攻击框](SilkSong/Source/Project/AttackBox.cpp#L46-L67)收到事件。下劈命中存活的敌人时，角色反弹，再通过 [GameModeHelper](SilkSong/Source/Project/GameModeHelper.cpp#L15-L21) 请求结算。 |
| 结算 | [DamageSystem](SilkSong/Source/Project/DamageSystem.cpp#L9-L16)先调用[敌人的受击逻辑](SilkSong/Source/Project/Enemy.cpp#L93-L121)，再依次通知受击方和攻击方。 |
| 回收 | [Actor::Destroy](SilkSong/Source/Engine/Objects/Actor.cpp#L83-L119)把对象和子对象放进待删除集合。[World](SilkSong/Source/Engine/Core/World.cpp#L83-L91)统一调用 `EndPlay`、移出集合并释放对象。 |

**为什么延迟销毁？** 在更新对象的途中直接删除它，可能让正在遍历的容器失效。把请求和回收分开，就能明确对象在哪一步离开世界。这个例子还有个细节，常规帧的[计时器回调](SilkSong/Source/Engine/Core/World.cpp#L128-L141)排在回收之后，所以 80 ms 表示发出请求的时机。

## 引擎结构

| 模块 | 源码入口 | 关注点 |
| --- | --- | --- |
| 主循环 | [Engine::Run](SilkSong/Source/Engine/Core/game.cpp#L71-L102) → [World::Update](SilkSong/Source/Engine/Core/World.cpp#L34-L91) | 每帧如何组织碰撞子步、输入、关卡和对象更新 |
| 组件 | [Actor.h](SilkSong/Source/Engine/Objects/Actor.h#L94-L107) · [Actor.cpp](SilkSong/Source/Engine/Objects/Actor.cpp#L142-L167) | 组件注册，父子对象的位置、旋转与缩放 |
| 物理与碰撞 | [空间分区](SilkSong/Source/Engine/Core/World.cpp#L163-L174) · [碰撞层](SilkSong/Source/Engine/Tools/CollisionManager.cpp#L7-L37) | 从同一区域内的候选对象筛出需要检测的组合 |
| 输入与时间 | [动作绑定](SilkSong/Source/Project/Player.cpp#L343-L375) · [Timer](SilkSong/Source/Engine/Tools/Timer.cpp#L20-L38) | 按下、持续、松开三种输入，以及单次和重复回调 |
| 画面 | [World::Render](SilkSong/Source/Engine/Core/World.cpp#L177-L194) · [Animator](SilkSong/Source/Engine/Components/Animator.cpp) | 绘制顺序、帧动画与画面提交 |

## 构建与操作

在 Windows 上使用 Visual Studio 2022、MSVC v143、Windows SDK 10 和 EasyX（原开发版本 20240601）。打开 [SilkSong.sln](SilkSong.sln)，选择 **x64**。对应的[项目配置](SilkSong/SilkSong.vcxproj#L349-L380)指定了 C++17 和两组源码头文件目录。运行时保留 [Asset](SilkSong/Asset) 的相对目录结构。

<details>
<summary>默认键位与场景</summary>

| 操作 | 按键 |
| --- | --- |
| 移动、观察、疾跑 | WASD、空格 |
| 攻击、跳跃、冲刺、闪避 | J、K、F、L |
| 上挑、下劈 | W + J、S + J |
| 飞镖、治疗、格挡 | Q、E、X |
| 近战、远程或空中钩锁、突刺 | I、O、U |

菜单里的 `CHANGE THEME` 可切换主题，两个入口分别通往泪水之城和苔藓洞穴。按键可以在游戏内调整。

</details>

## 演示与资料

[画面一](https://codebus.cn/f/a/0/0/734/QQ20250130-105746.png)　·　[画面二](https://codebus.cn/f/a/0/0/734/QQ20250130-105855.png)　·　[画面三](https://codebus.cn/f/a/0/0/734/QQ20250130-105947.png)　·　[早期接口说明与示例](https://github.com/zbioii/SilkSong1.0/blob/e7eb237b9b8330dcba69051c74353ef5c8c169ea/README.md)

游戏示例参考《空洞骑士》和《丝之歌》。美术与音频包含原作及社区素材，部分来自 [The Spriters Resource](https://www.spriters-resource.com/search/?q=Hollow+Knight) 和相关 Wiki，仅用于学习演示。素材权利归各自权利人所有。
