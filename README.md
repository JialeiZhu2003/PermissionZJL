<!-- Deleted:# PermissionZJL -->
<!-- Deleted:Demo of open-source libraries used by JialeiZhu  -->

# PermissionZ

[![](https://jitpack.io/v/JialeiZhu2003/PermissionZJL.svg)](https://jitpack.io/#JialeiZhu2003/PermissionZJL)

**一个用于简化 Android 运行时权限申请的轻量级 Kotlin 库。**

将原生的“申请权限 → 接收系统回调”流程，封装为一行调用：

```kotlin
PermissionZ.request(this, Manifest.permission.CALL_PHONE) { allGranted, deniedList ->
    if (allGranted) {
        // 所有权限均已授予
    } else {
        // deniedList：被拒绝的权限列表
    }
}
```

## 项目信息

| 项目 | 内容 |
|---|---|
| 项目类型 | Android 开源库 / SDK |
| 当前版本 | `1.0.2` |
| 最低系统版本 | Android 10（`minSdk 29`） |
| 开发语言 | Kotlin |
| 发布平台 | JitPack |
| 依赖坐标 | `com.github.JialeiZhu2003:PermissionZJL:1.0.2` |
| 开源协议 | Apache License 2.0 |

## 功能

- 支持一次申请一个或多个运行时权限
- 返回整体授权结果和被拒绝的权限列表
- 内部自动创建并复用无界面 `Fragment`
- 调用方无需手动处理权限请求码和回调注册
- 发布产物包含源码包，接入后可在 IDE 中查看库源码

## 快速接入

### 1. 添加 JitPack 仓库

在项目的 `settings.gradle.kts` 中添加：

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

### 2. 添加依赖

在应用模块的 `build.gradle.kts` 中添加：

```kotlin
dependencies {
    implementation("com.github.JialeiZhu2003:PermissionZJL:1.0.2")
}
```

### 3. 声明权限

库只负责发起权限申请，所需权限仍需要由接入应用在 `AndroidManifest.xml` 中声明。

例如申请拨打电话权限：

```xml
<uses-permission android:name="android.permission.CALL_PHONE" />

<uses-feature
    android:name="android.hardware.telephony"
    android:required="false" />
```

请根据实际业务替换为相机、定位、通知等权限。

## 使用示例

### 申请单个权限

```kotlin
import android.Manifest
import android.os.Bundle
import android.widget.Button
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.example.permissionzjl.zjldev.PermissionZ

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        findViewById<Button>(R.id.requestButton).setOnClickListener {
            PermissionZ.request(
                this,
                Manifest.permission.CALL_PHONE
            ) { allGranted, deniedList ->
                val message = if (allGranted) {
                    "权限已授予"
                } else {
                    "以下权限被拒绝：${deniedList.joinToString()}"
                }

                Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```

### 申请多个权限

```kotlin
PermissionZ.request(
    this,
    Manifest.permission.CAMERA,
    Manifest.permission.RECORD_AUDIO
) { allGranted, deniedList ->
    if (allGranted) {
        // CAMERA 和 RECORD_AUDIO 均已授予
    } else {
        // 处理 deniedList 中的权限
    }
}
```

### 回调参数

| 参数 | 类型 | 含义 |
|---|---|---|
| `allGranted` | `Boolean` | 本次申请的权限是否全部授予 |
| `deniedList` | `List<String>` | 被拒绝的权限名称列表 |

## 实现思路

项目由两个核心类组成：

```text
Library/src/main/java/com/example/permissionzjl/zjldev/
├── PermissionZ.kt
└── InvisibleFragment.kt
```

### PermissionZ

对外提供单例入口，隐藏内部 `Fragment` 操作：

1. 通过固定 tag 查找已有的 `InvisibleFragment`
2. 不存在时创建，并通过 `commitNow()` 添加到 `FragmentManager`
3. 存在时直接复用
4. 将权限和回调转交给 `InvisibleFragment`

### InvisibleFragment

负责实际发起权限申请并接收系统回调：

1. 不加载布局，不显示界面
2. 保存调用方传入的回调
3. 调用系统权限申请 API
4. 在 `onRequestPermissionsResult` 中汇总授权结果
5. 将 `allGranted` 和 `deniedList` 回调给调用方

整体流程：

```text
调用 PermissionZ.request
        ↓
创建或复用 InvisibleFragment
        ↓
发起系统权限申请
        ↓
系统回调 onRequestPermissionsResult
        ↓
汇总授权 / 拒绝结果
        ↓
回调调用方
```

## 项目结构

```text
PermissionZJL/
├── app/                 # 示例应用
├── Library/             # 权限库模块
│   ├── build.gradle.kts
│   └── src/main/java/com/example/permissionzjl/zjldev/
│       ├── PermissionZ.kt
│       └── InvisibleFragment.kt
├── gradle/
├── LICENSE
└── README.md
```

## 发布与验证

当前版本通过 JitPack 发布：

- GitHub：<https://github.com/JialeiZhu2003/PermissionZJL>
- JitPack：<https://jitpack.io/#JialeiZhu2003/PermissionZJL>
- 当前坐标：`com.github.JialeiZhu2003:PermissionZJL:1.0.2`

本地验证发布产物：

```bash
./gradlew :Library:publishToMavenLocal
```

发布新版本的基本流程：

```bash
git status
git add .
git commit -m "release: x.y.z"
git push origin main

git tag x.y.z
git push origin x.y.z
```

推送 tag 后，在 JitPack 页面触发对应版本构建。构建成功后，将依赖中的版本号更新为新 tag。

发布产物包括：

- `PermissionZJL-x.y.z.aar`
- `PermissionZJL-x.y.z.pom`
- `PermissionZJL-x.y.z.module`
- `PermissionZJL-x.y.z-sources.jar`

其中源码包用于支持接入方在 Android Studio 中跳转查看库源码。

已在独立工程中验证：

- 添加 JitPack 仓库后可以正常解析依赖
- External Libraries 中可看到 `PermissionZJL:1.0.2@aar`
- 可以调用 `PermissionZ.request` 发起权限申请
- 授权和拒绝结果均可通过回调返回

<!-- 可在此补充接入验证截图，例如 External Libraries 中的 AAR 依赖截图 -->
<!-- 可在此补充权限弹窗或授权结果 Toast 的运行截图 -->

## 版本记录

| 版本 | 状态 | 说明 |
|---|---|---|
| `1.0.2` | 当前可用 | 完成 JitPack 发布，并在独立工程中验证依赖接入与权限申请 |
| `1.0.0` / `1.0.1` | 历史构建记录 | 用于验证和修正发布配置，不建议使用 |

## 已知限制与后续计划

当前版本以验证权限库封装和完整发布流程为目标，仍有以下限制：

- 尚未处理“不再询问”后的设置页引导
- 尚未提供权限申请前的用途说明弹窗
- 尚未处理多个权限请求同时发起的并发场景
- 内部使用的 `requestPermissions` / `onRequestPermissionsResult` 已标记为 deprecated，后续计划迁移到 Activity Result API
- 后续计划补充协程形式的挂起 API，以及更完善的示例和测试

## License

```text
Copyright 2026 Jialei Zhu

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```