# SilkSong1.0 · 2D 引擎与横版动作游戏

**本科毕业设计**　·　C++17　·　EasyX　·　Windows

本科毕设期间，我参考 [BitingStorm/SilkSong](https://github.com/BitingStorm/SilkSong) 学习了小型 2D 引擎的实现，并在此基础上做了修改。这里以一次下劈为例，梳理动画通知、碰撞判定、伤害结算和对象回收如何配合。

**公开版本说明**　[本仓库的源码快照](https://github.com/zbioii/SilkSong1.0/tree/e7eb237b9b8330dcba69051c74353ef5c8c169ea/SilkSong/Source)与[参考项目的这一版](https://github.com/BitingStorm/SilkSong/tree/c4cf9edf7e01136ced79024d07aa244490013b41/SilkSong/Source)内容一致。当前公开快照没有体现毕设中的个人改动，下面的图解和分析以这份公开代码为准。

[引擎源码](SilkSong/Source/Engine)　·　[玩法源码](SilkSong/Source/Project)　·　[Visual Studio 工程](SilkSong.sln)　·　[回到主页](https://github.com/zbioii)

## 一次下劈，从生成到回收

一个攻击框可以已经存在，但还没有开始判定命中。下图跟踪单个 `AttackBox`。两个计时器都从构造阶段开始计时。

![攻击框刚创建时不检测碰撞，30 ms 后开启重叠检测，80 ms 后请求销毁](docs/attack-window.svg)

[构造函数](SilkSong/Source/Project/AttackBox.cpp#L14-L27)配置了两个时间点。引擎在更新时检查计时器，实际回调可能比图中的时间更晚。

| 步骤 | 引擎与玩法如何配合 |
| --- | --- |
| 生成 | [攻击输入](SilkSong/Source/Project/Player.cpp#L475-L514)和[下劈动画通知](SilkSong/Source/Project/Player.cpp#L181-L187)各有一个创建入口。这里跟踪动画通知生成的攻击框。 |
| 检测 | [碰撞组件](SilkSong/Source/Engine/Components/Collider.cpp#L147-L176)检查双方的碰撞层、已有重叠记录和几何相交。新重叠才触发开始事件。 |
| 命中 | [攻击框](SilkSong/Source/Project/AttackBox.cpp#L46-L67)收到事件。下劈命中存活的敌人时，角色反弹，再通过 [GameModeHelper](SilkSong/Source/Project/GameModeHelper.cpp#L15-L21) 请求结算。 |
| 结算 | [DamageSystem](SilkSong/Source/Project/DamageSystem.cpp#L9-L16)先调用[敌人的受击逻辑](SilkSong/Source/Project/Enemy.cpp#L93-L121)，再依次通知受击方和攻击方。 |
| 回收 | [Actor::Destroy](SilkSong/Source/Engine/Objects/Actor.cpp#L83-L119)把对象和子对象放进待删除集合。[World](SilkSong/Source/Engine/Core/World.cpp#L83-L91)统一调用 `EndPlay`、移出集合并释放对象。 |

**为什么延迟销毁？** 在更新对象的途中直接删除它，可能让正在遍历的容器失效。把请求和回收分开，就能明确对象在哪一步离开世界。这个例子还有个细节，常规帧的[计时器回调](SilkSong/Source/Engine/Core/World.cpp#L128-L141)排在回收之后，所以 80 ms 表示发出请求的时机。

## 同一次下劈，会扣两次血吗？

沿着代码找，能找到两处 `CreateObject<AttackBox>()`。要回答这个问题，需要把**攻击框实例数、重叠事件数、实际扣血次数**分开看。

1. **创建。** [输入回调](SilkSong/Source/Project/Player.cpp#L475-L514)在判断攻击方向前就创建了一个框。向下攻击分支把它设为 `None`，但构造时注册的开启计时器还在。[动画索引 1 的通知](SilkSong/Source/Project/PlayerAnimator.cpp#L327-L328)执行时，[另一个回调](SilkSong/Source/Project/Player.cpp#L181-L187)还会创建一个框。
2. **重叠。** [Collider::Insert](SilkSong/Source/Engine/Components/Collider.cpp#L147-L176)记录的是一对碰撞组件。持续重叠不会反复触发这对组件的开始事件，另一个攻击框却有自己的记录。
3. **伤害。** [Enemy::TakeDamage](SilkSong/Source/Project/Enemy.cpp#L93-L115) 在 `hurtTimer > 0` 时提前返回。有效受击会把计时器设为 0.1 秒。即使有两次重叠，也不能直接推导出两次扣血。

还有一个容易忽略的先后关系。[下劈反弹](SilkSong/Source/Project/AttackBox.cpp#L46-L65)发生在请求伤害之前。因此，看到角色弹起，只能说明走到了反弹分支。

<details>
<summary>如何用断点核对一次攻击</summary>

| 观察位置 | 记录什么 |
| --- | --- |
| [AttackBox 构造函数](SilkSong/Source/Project/AttackBox.cpp#L14-L27) | 记录实例地址和调用栈，区分输入与动画通知。 |
| [OnOverlap](SilkSong/Source/Project/AttackBox.cpp#L46-L65) | 对照攻击框地址和目标地址，确认两次事件是否属于同一个敌人。 |
| [Enemy::TakeDamage](SilkSong/Source/Project/Enemy.cpp#L93-L102) | 检查 `hurtTimer`、`realValue` 及生命值前后差，区分提前返回和实际扣血。 |
| [World::Update](SilkSong/Source/Engine/Core/World.cpp#L83-L91) | 对照待回收对象的地址，确认每个攻击框何时被移除。 |

这里给出的是源码分析和验证方法。计时器使用[单调时钟](SilkSong/Source/Engine/Tools/Timer.cpp#L20-L37)，长时间停在断点上会改变时序。核对毫秒级行为时可以用不暂停执行的跟踪点。

</details>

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

## 参考项目与画面来源

[Arty 的项目介绍](https://codebus.cn/arty/silksong-2)　·　[原项目画面一](https://codebus.cn/f/a/0/0/734/QQ20250130-105746.png)　·　[原项目画面二](https://codebus.cn/f/a/0/0/734/QQ20250130-105855.png)　·　[原项目画面三](https://codebus.cn/f/a/0/0/734/QQ20250130-105947.png)　·　[早期接口说明与示例](https://github.com/zbioii/SilkSong1.0/blob/e7eb237b9b8330dcba69051c74353ef5c8c169ea/README.md)

游戏示例参考《空洞骑士》和《丝之歌》。美术与音频包含原作及社区素材，部分来自 [The Spriters Resource](https://www.spriters-resource.com/search/?q=Hollow+Knight) 和相关 Wiki，仅用于学习演示。素材权利归各自权利人所有。
