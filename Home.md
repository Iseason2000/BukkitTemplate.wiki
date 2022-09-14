# BukkitTemplate WIKI

> 本WIKI将详细介绍BukkitTemplate的每一部分，以帮助您详细了解项目

## 项目结构

~~~ tex
BukkitTemplate
├─ build.gradle.kts       # 项目构建脚本
├─ gralde.properties      # 项目配置
├─core                    # 核心模块
│  ├─src                  # 核心代码
│  └─build.gradle.kts     # 核心构建脚本
├─gradle
│  └─wrapper              # gradle warpper
└─plugin                  # 插件模块
    ├─libs                # 本地外部依赖,jar包请放这里
    ├─src  
    │   └─main
    │       ├─kotlin      # 插件kotlin代码
    │       └─resources   # 插件资源文件
    └─build.gradle.kts    # 插件构建脚本
~~~

其他的文件不重要，不予说明,但不代表能删

在项目根目录下的`build.gradle.kts`是整个项目的构建脚本，项目为多模块项目，有`core`和`plugin`2个子项目，在运行项目的 `build` 时会先运行 `core` 和 `plugin` 的build任务

插件模板提供的**模板代码**位于**core**模块下，非必要请不要修改

您的插件代码应该放在**plugin**模块里，项目默认提供了一个叫 **TemplatePlugin **的插件模板代码供您参考,您可以直接构建

`gralde.properties` 是整个项目的配置，包括插件配置及构建配置

~~~properties
# 插件信息
## 插件名
pluginName=TemplatePlugin
## 包名
group=com.example.bukkit.templateplugin
## 作者
author=Iseason
## jar包输出路径,windows下特殊字符前需要加\转义，默认输出到项目根目录的build文件夹下
jarOutputFile=\.\.\\build
## 插件版本
version=1.0


# api设置
kotlinVersion=1.7.10
shadowJarVersion=7.1.2


# 编译设置
## 是否混淆
obfuscated=false
## 是否删除未使用代码
shrink=true
## exposed 数据库框架版本
exposedVersion=0.39.2
kotlin.code.style=official
kotlin.incremental=true
kotlin.incremental.java=true
kotlin.caching.enabled=true
kotlin.parallel.tasks.in.project=true
org.gradle.caching=true
org.gradle.parallel=true
~~~

**由于默认启用缓存，在修改gralde.properties之后需要运行`clean`任务才能生效，修改编译设置需要修改代码才能生效**

---

## 核心库结构

> 核心库99%的代码都是我自己写的，部分设计灵感参考了 Taboolib、Bentobox 项目

核心库分为Java与Kotlin2部分

Java代码作为插件的入口，负责下载依赖、设置依赖环境、启动插件

Kotlin部分为插件的功能部分

#### Java部分

结构，具体说明请看javadoc或者翻源码

~~~tex
java
└─top
    └─iseason
        └─bukkittemplate
            │  BukkitTemplate.java             # 插件入口
            │  DisableHook.java                # 小工具，用于在插件注销时运行特定任务
            │
            └─dependency
                    ClassInjector.java         # 依赖注入功能，为了兼容java17使用了Unsafe，可能会报错，但无影响
                    DependencyDownloader.java  # 依赖下载器
                    DependencyManager.java     # plugin.yml中的依赖管理
                    XmlDependency.java         # pom.xml解析器
~~~

#### Kotlin部分

~~~tex
kotlin
└─top
    └─iseason
        └─bukkittemplate
            ├─command         # 命令模块
            ├─config          # 配置模块
            │  └─annotations
            ├─debug           # debug模块
            ├─hook            # 插件依赖模块
            ├─ui              
            │  ├─container    # UI模块-容器
            │  └─slot         # UI模块-槽
            └─utils           
                ├─bukkit      # Bukkit工具模块
                └─other       # 其他工具模块
~~~

其中`command`、`config`、`debug`、`hook`、`ui`、模块**相互独立**，互不影响，即开即用

---

## 核心库模块说明

### 编译篇-包名重定向

`core`模块在编译阶段会重命名为`你的包名.libs.core`

在 `plugin`模块下的`implementation`声明的依赖将默认被打包到 `你的包名.libs`路径下

你可以在 tasks 中的 shadowJar 任务下

声明 `relocate("org.bstats", "$groupS.libs.bstats")`的形式指定重定向的包名

~~~ kotlin
shadowJar {
        relocate("top.iseason.bukkittemplate", "$groupS.libs.core")
        relocate("org.bstats", "$groupS.libs.bstats")
        relocate("io.github.bananapuncher714.nbteditor", "$groupS.libs.nbteditor")
    	...
    }
~~~

---

### 编译篇-混淆与代码优化

如果在 `gralde.properties` 中开启了 `obfuscated` 选项则所有class文件将会进行混淆并打平，a.class、b.class 格式

如果在 `gralde.properties` 中开启了 `shrink` 选项则将会删除未被使用的代码与类，此项默认开启

如果你不想要某个类被混淆或者删除未使用代码

请按照`Proguard`格式在`plugin`模块中的 `build.gradle.kts`的 `ProGuardTask` 中添加如下内容

保存 com.example.Test 类

~~~ kotlin
keep("class com.example.Test {*;}")
keepnames("class com.example.Test {*;}")
~~~

关于 `keep` 方法

| 保留内容                         | 防止被删除或者重命名   | 防止重命名                 |
| -------------------------------- | ---------------------- | -------------------------- |
| 类和成员                         | keep                   | keepnames                  |
| 仅类成员                         | keepclassmembers       | keepclassmembernames       |
| 如果类成员纯在，则保留类和类成员 | keepclasseswithmembers | keepclasseswithmembernames |

更多 **ProGuard** 的信息自行百度

参考链接

https://www.jianshu.com/p/47ddf0a9d07e

https://github.com/Guardsquare/proguard

---

### 加载篇

使用本模板的bukkit插件入口为 `top.iseason.bukkittemplate.BukkitTemplate` 

其会在编译阶段重定向为 `你的包名.libs.core.BukkitTemplate` 无需修改`plugin.yml`中的 main

入口类使用Java编写

由于bukkit每次加载插件都是通过**new一个插件主类对象**的形式，为了在kotlin中实现插件主类为**单例模式**,故而将bukkit主类与kotlin主类分开，

Kotlin 端的主类需要继承 `KotlinPlugin` 并利用`object`构建单例模式

~~~ kotlin
object TemplatePlugin : KotlinPlugin() {
    
    override fun onAsyncLoad() {
        info("异步加载")
    }

    override fun onEnable() {
        info("同步启用")
    }

    override fun onAsyncEnable() {
        info("异步启用")
    }

    override fun onDisable() {
        info("同步禁用")
    }
}
~~~

BukkitTemplate 作为bukkit的入口在其**构造方法**中有如下代码

~~~java
CompletableFuture.supplyAsync(() -> {          // 异步线程，为了热加载/重载不卡主线程
    DependencyManager.parsePluginYml();        // 解析plugin.yml中的依赖并加入classloader
    classes = loadClass();                     // 遍历包中的所有类，找到kotlin入口
    return findInstance();
}).exceptionally(throwable -> {   // 处理报错
    throwable.printStackTrace();
    onDisable();
    this.getLogger().warning("插件依赖异常，已注销插件!");
    return null;
}).thenAcceptAsync(instance -> {               // 唤醒插件
    if (instance == null) return;
    ktPlugin = instance;
    instance.onAsyncLoad();                    // 调用 KotlinPlugin::onAsyncLoad()
    setEnabled(true);                          // 设置为Enable 所以可以创建BukkitTask
    Bukkit.getScheduler().runTask(this, instance::onEnable);                    // 调用 KotlinPlugin::onEnable()
    Bukkit.getScheduler().runTaskAsynchronously(this, instance::onAsyncEnable); // 调用 KotlinPlugin::onAsyncEnable()
}).exceptionally(throwable -> {    // 处理报错
    throwable.printStackTrace();
    this.getLogger().warning("插件加载异常!");
    return null;
});
~~~

你可以看到，为了让KotlinPlugin的方法在调用时不会因为缺少依赖而报错，所以一切操作都是在依赖加载后进行的，而依赖的下载时间是难以预料的，所以插件的加载顺序与原版不一样。但如果依赖已下载完成，那么差别不会很大。

关于依赖的加载

在 plugin 模块中的 `plugin.yml` 中 声明运行时依赖

~~~ yaml
# 依赖管理
runtime-libraries:
  # 依赖的存放路径
  # 如果以@Plugin开头则将以插件配置文件夹为起点
  libraries-folder: 'libraries'
  # 远程仓库，按顺序检索可用的包
  repositories:
    - https://maven.aliyun.com/repository/public/
    - https://repo.maven.apache.org/maven2/
  # 依赖 group:artifact:version 格式,默认添加了Kotlin的运行依赖
  # ${kotlinVersion}为编译时替换的占位符，等于kotlin的版本，在gradle.properties 中修改
  libraries:
    - org.jetbrains.kotlin:kotlin-stdlib-jdk8:${kotlinVersion}
#    - org.jetbrains.exposed:exposed-core:${exposedVersion}
#    - org.jetbrains.exposed:exposed-dao:${exposedVersion}
#    - org.jetbrains.exposed:exposed-jdbc:${exposedVersion}
#    - org.jetbrains.exposed:exposed-java-time:${exposedVersion}
#    - com.zaxxer:HikariCP:4.0.3
#    - org.jetbrains.kotlin:kotlin-reflect:${kotlinVersion}

~~~

也可以通过 `DependencyDownloader` 类来使用代码下载依赖

~~~ kotlin
DependencyDownloader()
    .addRepository("https://maven.aliyun.com/repository/public")
    .downloadDependency("mysql:mysql-connector-java:8.0.30")
~~~

---

### 注销篇

核心在插件注销时会默认进行一些任务，使你可以从这些重复的代码中解放出来

~~~java
    @Override
    public void onDisable() {
        if (ktPlugin != null)
            ktPlugin.onDisable();
        Bukkit.getScheduler().cancelTasks(this);  // 取消所有bukkittask
        HandlerList.unregisterAll(this);          // 注销所有Event Listener
        DisableHook.disableAll();
    }
~~~

你会发现有个 `DisableHook`

~~~ java
/**
 * 在插件 onDisable 时自动调用 onDisable() 方法
 */
public class DisableHook {
    private static final ArrayList<DisableTask> tasks = new ArrayList<>();

    /**
     * 运行所有注册的任务，会在插件 onDisable 时自动调用
     */
    public static void disableAll() {
        for (DisableTask task : tasks) {
            try {
                task.onDisable();
            } catch (Throwable ignored) {
            }
        }
    }
    /**
     * 添加一个在插件onDisable 时调用的任务
     *
     * @param task 任务
     */
    public static void addTask(DisableTask task) {
        tasks.add(task);
    }

    public interface DisableTask {
        void onDisable();
    }
}

~~~

核心的 命令、配置、数据库模块均添加了一个DisableTast，用于注销功能

不过你也可以手动调用来注销

命令: `CommandHandler.unregisterAll()`

配置: `ConfigWatcher.onDisable()`

数据库: `DatabaseConfig.closeDB()`

---

### 命令篇

命令由"树"而生，数据结构也是树状的，由一个个基本单位"节点组成"

这个节点就是 `CommandNode` 类

命令的默认**权限**为 `插件名称.根节点.子节点1.子节点2...`的形式

你可以修改 `CommandNode` 的 `permission` 属性来修改权限

模块提供了多种方式来构建命令，但是始终是对 `CommandNode` 的修改而已

使用 `CommandNode::addSubNode(node: CommandNode)`来添加子节点

使用 `CommandNode::registerAsRoot()` 将根节点注册

推荐的命令构建方式如下，充分利用了kotlin的高阶函数特性

~~~ kotlin
command("test1") {
    description = "测试命令1"
    alias = arrayOf("test2", "test3")
    node("node") {
        description = "测试节点"
        default = PermissionDefault.OP
        isPlayerOnly = true
        param("<参数>", suggest = listOf("asda", "zxc", "qwee"))
        
        executor {	//当节点执行时 it 为命令发送者;this为参数集合，提供next<T>()等方法
           val param = next<String>() //获取第一个参数，并转为String类型
           println(param)
        }
    }
}
~~~

所有的语法糖都是为了修改 `CommandNode`

~~~ kotlin
open class CommandNode(
    /**
     * 节点名称
     */
    val name: String,
    /**
     * 节点别名
     */
    var alias: Array<String>? = null,
    /**
     * 描述
     */
    var description: String? = null,
    /**
     * 默认执行权限
     */
    var default: PermissionDefault = PermissionDefault.TRUE,
    /**
     * 是否异步执行
     */
    var async: Boolean = false,
    /**
     * 参数列表
     */
    var params: List<Param> = listOf(),
    /**
     * 是否仅玩家执行
     */
    var isPlayerOnly: Boolean = false,
    /**
     * 命令执行
     */
    open var onExecute: (Params.(sender: CommandSender) -> Unit)? = null
)
~~~

你完全可以以自己的方式构建命令

在 `onExcute` lambda中 你可以抛出 `ParmaException` 命令会捕获这个异常并将消息发送给命令发送者从而避免 if + return 的频繁使用

~~~ kotlin
executor {
    val operation = next<String>()
    if (operation !in setOf("add", "set", "remove"))
        throw ParmaException("&7参数 &c${operation}&7 不是一个有效的操作,支持的有: add、set、remove")
}
~~~

获取命令参数的方式有3种 在 `onExcute` 中

~~~ kotlin
executor {
    next<String>() //获取下一个参数，不存在则抛出 ParmaException
    nextOrNull<Int>() //获取下一个参数或者返回null
    getParam<Player>(0) //获取下表为0的参数，不存在则抛出 ParmaException
    getOptionalParam<Material>(0) //获取下表为0的参数或者返回null
}
~~~

默认支持的参数类型有 `Player` 、`OfflinePlayer`、 `Int`、 `Double` 、`String` 、`PotionEffectType` 以及所有 `枚举`

你可以添加自定义类型，以Player类型为例

~~~ kotlin
ParamAdopter(Player::class.java, errorMessage = { "&7玩家 &c${it} &7不存在!" }) {
        if (it.length == 36) {
            runCatching { Bukkit.getPlayer(UUID.fromString(it)) }.getOrNull()
        } else Bukkit.getPlayerExact(it)
    }.register()
~~~

`CommandHandler`类是命令的管理类

使用 `CommandHandler::clearPermissions()` 删除所有命令注册的权限

使用 `CommandHandler::unregisterAll()` 注销所有命令节点 `unregister(commandNode: CommandNode)` 注销单个根节点

使用 `CommandHandler::register(commandNode: CommandNode)` 注册一个根节点

使用 `CommandHandler::updateCommands()` 更新命令tab补全

---

### 配置篇

配置类通过反射来修改类中的字段，避免bukkit的Hashmap读取造成的性能损失。

**以读取时的额外性能换来读取的方便与速度,同时做到了"所见即所得"，以及避免了配置迁移的问题**

配置的核心是`SimpleYAMLConfig`类,目前只实现了yml配置

只需要继承 `SimpleYAMLConfig` 类

在 类上 声明 `@FilePath` 注解指定存放路径

将需要的键 加上`@Key` 注解，且以var声明字段

使用`@Comment`声明注释

~~~ kotlin
@FilePath("config.yml")
object Config : SimpleYAMLConfig() {

    @Key("test.test1.test2")
    @Comment("", "6666")
    var test = 0

    @Key
    @Comment("", "list 测试")
    var test3 = mutableListOf("12312", "asdfas46", "tew4q5t456wefg6s")

    @Key
    @Comment("", "set 测试")
    var set = mutableSetOf("asdasd", "asdasdas", "asdas")

    @Comment("", "map 测试")
    @Key
    var map = mutableMapOf("test" to mutableMapOf("1" to mutableMapOf('1' to 2), "2" to "2"), "test2" to 2)

    override fun onLoaded(section: ConfigurationSection) {
        println("loaded")
    }

    override fun onSaved(section: ConfigurationSection) {
        println("saved")
    }
}
~~~

`object`的单例模式不是必须的 你可以传入参数来动态创建配置

~~~ kotlin
open class SimpleYAMLConfig(
    /**
     * 默认配置路径，以.yml结尾，覆盖@FilePath
     */
    val defaultPath: String? = null,
    /**
     * 是否自动重载,当yml被修改时重载配置
     */
    var isAutoUpdate: Boolean = true,
    /**
     * 重载是否提示,如果你要自定义提示请关闭
     */
    var updateNotify: Boolean = true
)
~~~

---

### UI篇

本项目的ui框架设计的并不好，但足以应付大部分使用场景

模块默认提供了**基于箱子界面**的ui，你也可以模仿代码实现漏斗、熔炉、铁砧等界面,主要是重写`buildInventory()`方法

~~~ kotlin
/**
 * 箱子界面
 * @param title 标题
 * @param row 行数
 */
open class ChestUI(
    var title: String = "Chest UI",
    row: Int = 6,
    override var clickDelay: Long = 200L
) : BaseUI(row * 9) {

    override fun reset() {
        resetSlots()
    }
    
    override fun buildInventory(): Inventory = Bukkit.createInventory(this, super.size, title)

    override fun clone(): BaseUI {
        val chestUI = ChestUI(this.title, this.size / 9, this.clickDelay)
        slots.forEachIndexed { index, baseSlot ->
            chestUI.slots[index] = baseSlot?.clone(index)
        }
        return chestUI.also {
            it.lockOnBottom = lockOnBottom
            it.lockOnTop = lockOnTop
            it.async = async
            it.onClick = onClick
            it.onClicked = onClicked
            it.onOpen = onOpen
            it.onClose = onClose
        }
    }
    
}
~~~

一个ui由基本单位 `slot` 组成

默认提供了如下slot:

* Button 按钮，专注于点击事件

* Icon   图标，无点击事件，专注于显示

* IOSlot IO槽，专注于物品输入输出事件，进过特别设计与minecraft原生的界面一样，支持Shift、双击收集、拖拽等

  以上三者不是独立的，Button 与 IOSlot 都继承于 ClickSlot，都可以处理点击事件

~~~ kotlin
class MyUI : ChestUI("测试UI", row = 6, clickDelay = 500L){

    init {
        //批量设置背景图标
        setBackGround(Icon(ItemStack(Material.STONE), 0))
    }
	//一个消息按钮
    val messageButton = Button(
        ItemStack(Material.ANVIL).applyMeta {
            setDisplayName("${ChatColor.GREEN}按钮示例")
        },
    ).onClicked {
        it.whoClicked.sendColorMessage("&a 你点击了按钮")
    }.setup()
	//一个输入槽
    val inputSlot = IOSlot(4, placeholder = ItemStack(Material.HOPPER))
        .inputFilter {
            //过滤输入的物品,返回true才支持输入
            it.type == Material.APPLE
        }.onInput {
            // 输入之后的回调
            getViewers().lastOrNull()?.sendColorMessage("&a 放入了苹果")
            info("输入了苹果")
            messageButton.displayName = "&a强化苹果".toColor()
            messageButton.onClicked = {
                it.whoClicked.sendColorMessage("&a 你强化了苹果")
            }
        }.outputFilter {
            getViewers().lastOrNull()?.sendColorMessage("无法输出")
            false
        }.setup()
}

~~~

UI模块充分地利用了高阶函数，可在lambda中提供this与it指针，而无需显式指定，具体是什么在IDEA中会告诉你

当然你可以使用this@XXX来获取UI的对象而不是slot

~~~ kotlin
class MyUI : ChestUI("测试UI", row = 6, clickDelay = 500L){
    val messageButton = Button(
        ItemStack(Material.ANVIL).applyMeta {
            setDisplayName("${ChatColor.GREEN}按钮示例")
        },
    )
    .onClicked {// this:ClickSlot it:InventoryClickEvent IDEA中可见，如不可见说明版本太低或是Kotlin插件版本低
        it.whoClicked.sendColorMessage("&a 你点击了按钮")
        this      //ClickSlot对象
        this@MyUI //MyUI对象
        return@onClicked //从onClicked中退出
    }
}
~~~

#### 打开UI

模块提供了一个让某个玩家打开UI的语法糖

~~~ kotlin
/**
 * 打开某类UI，必要时可以修改,使用此api请确保该类有空构造函数
 */
inline fun <reified T : BaseUI> Player.openUI(builder: T.() -> Unit = {}) {
    try {
        openInventory(buildUI(builder))
    } catch (ex: Throwable) {
        ex.printStackTrace()
    }
}
~~~

你可以

~~~ kotlin
player.openUI<MyUI>()
player.openUI<MyUI> { //可以传入lambda动态修改ui
    title = it.displayName
}
~~~

普通的方式是

~~~ kotlin
player.openInventory(MyUI().build())
~~~

以上是单个UI的情况

#### 多页UI

对于多页UI，其实是单页UI的集合

模块提供了 `UIContainer` 与 `LazyUIContainer` 2种基础容器

~~~ kotlin
// 普通UI,传入UI对象
class MultiUI : UIContainer(arrayOf(Page1(), Page2(), Page3())) {
    override var onPageChanged: ((from: Int, to: Int) -> Unit)? = { from, to ->
//        info("from $from to $to")
    }
}
// 懒加载的UI,传入UIClass
class LazyMultiUI : LazyUIContainer(arrayOf(Page1::class.java, Page2::class.java, Page3::class.java)) {
    //重写以支持非空构造方法的类
    override fun onInit(clazz: Class<out BaseUI>): BaseUI {
        return clazz.newInstance()
    }
    override var onPageChanged: ((from: Int, to: Int) -> Unit)? = { from, to ->
//        info("from $from to $to")
    }
}

class Page1 : ChestUI("page1" + System.currentTimeMillis()) {
    val button = Button(ItemStack(Material.GREEN_WOOL), 4).onClicked {
        it.whoClicked.sendColorMessage("&a当前是第一页")
    }.setup()
    val last = Button(ItemStack(Material.PUMPKIN).applyMeta { setDisplayName("&c上一页".toColor()) }, 0).onClicked {
        getContainer()?.lastPage(it.whoClicked)
    }.setup()
    val next = Button(ItemStack(Material.MELON).applyMeta { setDisplayName("&a下一页".toColor()) }, 8).onClicked {
        getContainer()?.nextPage(it.whoClicked)
    }.setup()
}

class Page2 : ChestUI("page2" + System.currentTimeMillis()) {
    val button = Button(ItemStack(Material.GREEN_WOOL), 4).onClicked {
        it.whoClicked.sendColorMessage("&a当前是第二页")
    }.setup()
    val last = Button(ItemStack(Material.PUMPKIN).applyMeta { setDisplayName("&c上一页".toColor()) }, 0).onClicked {
        getContainer()?.lastPage(it.whoClicked)
    }.setup()
    val next = Button(ItemStack(Material.MELON).applyMeta { setDisplayName("&a下一页".toColor()) }, 8).onClicked {
        getContainer()?.nextPage(it.whoClicked)
    }.setup()
}

class Page3 : ChestUI("page3" + System.currentTimeMillis()) {
    val button = Button(ItemStack(Material.GREEN_WOOL), 4).onClicked {
        it.whoClicked.sendColorMessage("&a当前是第三页")
    }.setup()
    val last = Button(ItemStack(Material.PUMPKIN).applyMeta { setDisplayName("&c上一页".toColor()) }, 0).onClicked {
        getContainer()?.lastPage(it.whoClicked)
    }.setup()
    val next = Button(ItemStack(Material.MELON).applyMeta { setDisplayName("&a下一页".toColor()) }, 8).onClicked {
        getContainer()?.nextPage(it.whoClicked)
    }.setup()
}

~~~

### 数据库(可选)

模块对Exposed框架的数据库链接进行了封装

https://github.com/JetBrains/Exposed

使用 `DatabaseConfig` 类，该类继承 `SimpleYAMLConfig` 所以会在在插件目录生成 `database.yml` 配置文件

~~~ yaml
# 是否自动重连数据库,即重载配置
autoReload: true

# 数据库类型: 支持 MySQL、MariaDB、SQLite、H2、Oracle、PostgreSQL、SQLServer
database: H2

# 数据库地址
url: xxx

# 数据库名
dbName: databsename

# 数据库用户名，如果有的话
user: user

# 数据库密码，如果有的话
password: password

~~~

使用方法

~~~ kot
DatabaseConfig.load(false)
DatabaseConfig.initTables(...) //传入Exposed支持的Table
~~~

运行事务请使用 ` top.iseason.bukkittemplate.config.dbTransaction` 而不是 `transaction` 以避免多个插件使用expoesd造成的 自动选择 transaction 失败的异常

别忘了在`plugin.yml`中添加依赖

~~~ yaml
  libraries:
    - org.jetbrains.kotlin:kotlin-stdlib-jdk8:${kotlinVersion}
    - org.jetbrains.exposed:exposed-core:${exposedVersion}
    - org.jetbrains.exposed:exposed-dao:${exposedVersion}
    - org.jetbrains.exposed:exposed-jdbc:${exposedVersion}
    - org.jetbrains.exposed:exposed-java-time:${exposedVersion}
    - com.zaxxer:HikariCP:4.0.3

~~~

---

### Debug

模块提供了简单的DebugAPI，运用kotlin的顶层函数，你可以在任何地方使用

~~~ kotlin
info("消息")
debug("Debug") //只有当 SimpleLogger.isDebug 为true 时输出
warn("警告")
~~~

---

### 插件兼容(Hook)

插件兼容只有一个简单的抽象类,不满意可以不用

~~~ kotlin
/**
 * 软依赖钩子,需要传入依赖的名字
 */
abstract class BaseHook(val pluginName: String) {

    private var plugin = Bukkit.getPluginManager().getPlugin(pluginName)

    /**
     * 获取插件入口
     */
    fun getInstance(): Plugin {
        check(plugin != null) { "依赖 $pluginName 不存在, 你应该使用 hasHooked 方法检查一下再调用!" }
        return plugin!!
    }

    /**
     * 检查是否存在软依赖
     */
    val hasHooked get() = plugin != null

    /**
     * 检查软依赖是否存在
     */
    fun checkHooked() {
        plugin = Bukkit.getPluginManager().getPlugin(pluginName)
    }

}
~~~

---

### 工具类

工具类是我写代码过程中对一些常用方法的封装，下面只列出重要的

详细的请看 javadoc`top.iseason.bukkittemplate.utils` 包

**格式化颜色**

~~~ kotlin
"&a测试 #66ccff 测试".toColor() // 返回一个格式化的字符串，16进制只在1.17.1以上有效
listOf("111","222","333").toColor() //返回 List<String>
"agfaf".noColor() //删除颜色代码
~~~

**发送消息**

~~~ kotlin
commandSender.sendColorMessage("&a测试 #66ccff 测试")
commandSender.sendColorMessages("&a测试 #66ccff 测试","&a测试 #66ccff 测试")
commandSender.sendColorMessages(listOf("&a测试 #66ccff 测试","&a测试 #66ccff 测试")
~~~

**其他**

~~~ kotlin
// 快速注册一个事件
listen<PlayerLoginEvent> {
    player.sendColorMessage("#66ccff你好${player.name}")
}
// 添加一个BukkitTask
submit(delay = 10, period = 20, async = true) {
    println(1)
}
// 添加一个BukkitTask 使用默认参数
submit {
    println(1)
}
// 异步任务
runAsync {
    println("异步任务")
}
// 物品序列化与反序列化
val itemStack = ItemStack(Material.ANVIL)
        
val section = itemStack.toSection()
ItemUtils.fromSection(section)
        
val json = itemStack.toJson()
ItemUtils.fromJson(json)
        
val base64 = itemStack.toBase64()
ItemUtils.fromBase64ToItemStack(base64)
        
val byteArray = itemStack.toByteArray()
ItemUtils.fromByteArray(byteArray)

val listOf = listOf(ItemStack(Material.ANVIL), ItemStack(Material.ANVIL))
val toBase64 = listOf.toBase64()
ItemUtils.fromBase64ToItems(toBase64)

...
~~~



