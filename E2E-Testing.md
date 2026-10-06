# 真实客户端 E2E 测试

[← Wiki 首页](Home.md) · [容器示例](Inventory-and-Containers.md) · [异步错误](Async-Tasks-and-Errors.md) · [AI 编码指南](AI-Coding-Guide.md)

## 两类测试各自证明什么

1. `./gradlew test`：Java/JUnit 的无窗口契约测试，不启动完整 Minecraft client。
2. `python -m unittest discover -s examples -p 'test_client_e2e.py'`：Python 证据校验器单测，通过伪造、篡改、缺失和乱序事件确认 validator 会拒绝坏证据。它不模拟 Minecraft。
3. `examples/run_client_e2e.py --suite`：启动两个新的图形客户端，分别跑 `en_us`/GUI scale 2 和 `zh_cn`/scale 3，真实执行 UI、输入、游戏状态、容器和存档流程。

不要用 Python validator 单测代替游戏端测试，也不要把 GUI 还没点击、脚本刚加载当作客户端用例成功。

## 环境要求

- Java 17。
- 运行时配置对应的 Minecraft 1.20.1、Forge 47.x 与 KubeJS 依赖。
- Python 3 和 `psutil`（`python -m pip install psutil`）。
- 可用图形桌面和能运行 Minecraft client 的显卡/驱动。
- Gradle 8.8。runner 默认查找 Gradle 8.8 wrapper 缓存；找不到时传 `--gradle`。
- 首次下载依赖时允许联网；有完整缓存时可用默认 offline 模式。

## 运行整套验收

```bash
python examples/run_client_e2e.py \
  --suite \
  --java-home "/path/to/jdk-17" \
  --gradle "/path/to/gradle-8.8/bin/gradle" \
  --timeout 600
```

Windows PowerShell 示例（请换成本机真实路径）：

```powershell
$env:JAVA_HOME = "C:\Path\To\jdk-17"
python examples/run_client_e2e.py `
  --suite `
  --java-home $env:JAVA_HOME `
  --gradle "C:\Path\To\gradle-8.8\bin\gradle.bat" `
  --timeout 600
```

`--online` 允许 Gradle 下载缺失依赖。单次配置可以提供 `--run-id`, `--language en_us|zh_cn` 和 `--gui-scale 1..4`。E2E 每次都要求新目录，不覆盖已有 run ID；suite 的基础 run-id 最长 22 个字符。

## 报告在哪里

每次运行保存在 `run/e2e/<run-id>/`，证据在 `test-results/`：

- `report.json`：最终 PASS/FAIL、版本、必需阶段、检查错误。
- `events.jsonl`：逐阶段状态、运行 ID、语言、GUI scale 和测量证据。
- `gradle.log`：被 runner 启动的 Gradle/client 输出。
- `*.png`：实际 framebuffer 截图。
- `saves/PW_E2E_<run-id>/`：隔离测试世界。

`run/` 被 Git 忽略；不要把本机存档或报告提交到公共源码仓库。Release 验收档案如需共享，先删去本机用户名、绝对路径和无关个人数据。

## Fixtures 与断言

测试脚本可用命令准备固定地形/物品，但随后必须通过公开 Playwright API 对实际游戏结果做断言。例如箱子测试检查：真实 `ContainerScreen`、63 个菜单槽位、玩家槽取出 emerald 后游标有货、点击箱子槽后内容变化且游标清空、关箱/重开和 save/rejoin 后内容保留。只有 server/client 观测到的状态才是行为证据。

当前 suite 证明的是固定 vanilla/controlled single-player 流程，不代表任意模组屏幕、多玩家网络、其他 loader 或版本普遍兼容。
