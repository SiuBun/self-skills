---
name: vest-app-development
description: 用于同源 Android 马甲包的首次品牌配置、已运行项目的 UI 换皮、同类页面漏改排查和交付验收。区分可沿用的样式、必须保留的业务差异和需要独立核查的环境配置；不替代 Figma、接口接入或团队 Git 专项流程。
---

# 同源 Android 马甲包开发与换皮

## 先确定阶段

- **首次配置**：仅在刚检出且尚未改品牌时执行下文清单。已有品牌和环境配置的工程不要重跑首次配置。
- **存量换皮**：先确认改动范围、视觉基准和当前分支的业务差异，再按下文做场景核对与验收。只改样式时，不顺带改环境、接入协议、业务规则或分支历史。
- Figma 取证和 Android 还原分别由 `figma-design-analysis`、`figma-android-ui-reconstruction` 负责；通用布局、代码与控件设计遵循 `siubun`；接口、平台接入、分支同步由对应专项 skill 负责。本 skill 只解决同源衍生包的范围划分、漏改排查和验收。

## 首次品牌配置

仅替换首次配置所需的品牌标识，Kotlin 包路径与 `namespace` **不改**，保持同源便于同步主仓。项目名每次可能不同。
基线规则：以当前工程检出时的状态为基线，先读各文件当前值再改，不假设具体项目名。若工程里已有他包的值，除非用户明确要求，只读不改。

### 开始前由用户提供（缺则索取，不猜）
应用名、包名、Adjust key 一一对应，由用户在检出项目时确定：
- `APP_NAME`
- 正式包 applicationId
- `ADJUST_KEY`

测试包名：默认 `正式包名 + "test"`，但**必须向用户确认**后再改。

以下项按当前工程现有命名风格派生，先列给用户看，用户指定则以用户为准。后缀 = 正式包名相对主仓正式包名多出的部分：
- `app_scheme`：沿用主仓 scheme 写法并拼接后缀小写（范例：`circle` + `lite` → `circlelite`）
- 日志 tag 与 `rootProject.name`：主仓名 + 后缀首字母大写（范例：`Circle` + `Lite` → `CircleLite`）

Firebase 与正式 `google_server_client_id`：用户有真实配置就用真实的；暂时没有时，两者都必须替换为同步的临时占位值（见第 6 步），不能继续沿用主仓的正式 OAuth ID。占位配置仅供初始配置及构建检查，不能用于真实 Firebase 或 Google 登录，发布前须替换为该包的真实配置。

### 修改清单（以 Circle → CircleLite 为例）
1. `app/build.gradle.kts`（共 3 处）：`defaultConfig.applicationId` 与 flavor `local` 用测试包名；flavor `google` 用正式包名。
2. `app/src/main/res/values/values.xml`（测试）：`app_name`=`<APP_NAME> Test`、`app_id`=测试包名、`adjust_key`、`app_scheme`。
3. `app/src/google/res/values/values.xml`（正式）：`app_name`、`app_id`=正式包名、`adjust_key`、`app_scheme`、`google_server_client_id`。
4. 启动初始化里的日志 tag（范例：`startup/XLogInitializer.kt` 的 `.tag(...)`）。
5. `settings.gradle.kts`：`rootProject.name`（必改项，不要漏）。
6. Firebase：
   - google flavor 的 `google-services.json`：有真实文件则整体替换；否则临时占位——把 `project_number` 改一两位数字，并在全文件同步：`mobilesdk_app_id` 中的 project_number、所有 `client_id` 的数字前缀（包括嵌套的 OAuth 配置）、所有 `package_name`=正式包名。正式资源中的 `google_server_client_id` 必须同步替换为其中 `client_type: 3` 的临时 client_id，不能只修改 JSON 而遗漏资源。
   - `app/google-services.json`（local）：仅 `package_name` 改为测试包名；测试资源中原有的 `google_server_client_id=0` 保持不变。
7. 不在范围，保持原样：`api_url`、`tba_url`、各类 key、`app_name_vip`、`icon_app_name` 等图标、多语言文案里的品牌词；除非用户另行要求。
8. `gradle/gradle-daemon-jvm.properties` 是 IDE 生成物，不属于改名范围，不提交。

若新工程目录结构与上述路径不同，先按 `applicationId`、`app_name`、`adjust_key`、`app_scheme`、`rootProject.name`、`google-services.json` 全局检索定位，再对应修改。

### 流程
1. 读取上述文件当前值与 `git status`。
2. 向用户确认缺失输入（测试包名等），并展示完整“旧值 → 新值”计划。
3. 用户确认后再修改；用户说“先讨论/只说怎么改”时只列计划，不改代码。
4. 收尾校验：grep 旧包名、旧 adjust key、旧 project_number、旧 scheme、旧 tag 无遗留；两份 google-services.json 的 `package_name` 与对应 flavor 的 applicationId 一致；可运行 `./gradlew :app:assembleGoogleDebug`。

## 存量换皮

### 划分视觉和业务边界

- 对照当前衍生包实际可达的入口，先列明共享样式、该分支独有行为、设计未展示的状态。主仓或另一分支只能作参考，不用相似画面反推商品、权限、点击路由、状态机或请求条件。
- 同款视觉不等于复用页面。明确以另一页面为视觉基准时，只迁移目标页已有功能对应的样式、素材和布局关系；已有独立 Activity、Fragment 或 XML 不因换皮合并。比如匹配页可借用去电卡片和挂断样式，但不引入原来没有的昵称、价格或接听控件。
- 业务确认只是暂不展示时，静态显隐在布局中用 `gone`，不新建开关、不删除数据绑定或业务逻辑。检查 Kotlin 是否会把控件重新显示、约束是否仍正确。仍依赖业务条件的显隐不要改成静态。
- 普通与 VIP 共享改动回提前，分别列出共享内容和必须保留的分支专属行为。合并无冲突并不证明专属购买入口、钱包收集或弹窗路由仍正确；对照实际调用链，按团队 Git 流程执行同步。

### 排查同类漏改

- 发现一个漏改点时，按功能和实际可达入口列出同类页面、弹窗、复用控件及变体；核对布局、公共主题或资源、运行时覆盖三处，不能只搜同一个文件名或 XML 颜色。
- 底部弹窗先从基类盘点，再分为选择类、普通确认类和礼物、商店、会员等业务专用类。针对通用选择类对齐背景、确认按钮和选中效果，逐项检查无选项、预选、切换、可确认、不可确认及列表复用；不要用一套视觉覆盖专用弹窗，也不要改变默认值、回调或关闭规则。

### 验收与交付

- 按实际改动选择受影响的正式／测试构建和普通／VIP 分支组合，两组维度不可互相替代。涉及接入配置时，按专项流程核对每个构建实际使用的环境；编译成功不能证明环境正确。
- 分开记录编译与资源检查、分支行为检查、实机视觉对照。没有实机验证就明确说明，不把截图推断或编译通过当成设备效果已验收。
- 任务表和具体包的参数、节点 ID、路由、提交号属于项目记录，不固化为通用规则。

## 提交边界
- Android 工程改动默认不暂存、不提交、不推送，保留工作区供用户自行检查并提交；不能因为用户允许修改，就视为允许提交。仅用户另行明确要求提交工程时例外。
- 用户要求更新本 skill 时，同步修改 self-skills 仓库中的定义与本地安装版本；skill 定义更新单独提交并普通推送到已核实的 self-skills 远端，不与 Android 工程混在一起。
- 提交 skill 前检查 self-skills 仓库、分支、远端和暂存区；仅纳入本轮 skill 文件，不提交或覆盖用户已有的其他修改。缺少仓库或目标不明确时先询问，不编造路径、仓库或分支，不强推。
