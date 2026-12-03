# 错题单词本 · margin-words

面向 Android 的 Flutter 单词本：拍照或选图，通过对话提取和筛选单词，导入本地词库，再按日期翻卡复习。

**Flutter / Dart · Provider · SQLite · ML Kit OCR · FastAPI / LangGraph**

单词与复习记录保存在设备本地；对话提取依赖可访问的 Python 智能体服务。工程当前仅包含 Android 平台目录，原生入口为 Flutter 宿主。

## 界面预览

Android 模拟器原生运行截图，使用合成词条。运行环境见[截图说明](docs/screenshots/README.md)。

<p>
  <img src="docs/screenshots/01-today.png" width="230" alt="今日回顾（演示数据）" />
  <img src="docs/screenshots/02-flashcard-answer.png" width="230" alt="翻卡答案（演示数据）" />
  <img src="docs/screenshots/03-word-library.png" width="230" alt="本地词库（演示数据）" />
</p>

## 使用流程

```mermaid
flowchart LR
    A[拍照或选择图片] --> B[本地 OCR]
    B --> C[对话提取与筛选]
    C --> D[确认或按指令导入]
    D --> E[SQLite 词库]
    E --> F[列表管理与翻卡复习]
```

- **对话提取**：结合当前照片、文字要求与已有候选词进行多轮筛选。
- **本地词库**：支持新增、合并、编辑、搜索、删除和已掌握标记。
- **翻卡回顾**：按学习日期查看词条，记录复习次数与状态。
- **权限与异常处理**：区分权限拒绝、识别无结果、服务连接失败和请求超时。

## 实现入口

| 方向 | 代码 |
| --- | --- |
| 页面状态与对话流程 | [ChatController](lib/state/chat_controller.dart)、[聊天页面](lib/ui/pages/chat_page.dart) |
| 本地识别与权限 | [OCR 服务](lib/services/ocr_service.dart)、[权限服务](lib/services/permission_service.dart) |
| 智能体请求与响应 | [聊天接口](lib/services/chat_service.dart)、[Python 对话处理](agent/chat.py)、[LangGraph](agent/graph.py) |
| 数据库、合并与事务 | [数据库](lib/data/app_database.dart)、[WordDao](lib/data/word_dao.dart) |
| 列表与复习 | [全部单词](lib/ui/pages/all_words_page.dart)、[今日复习](lib/ui/pages/today_page.dart) |
| 文本解析与容错 | [解析测试](test/parsing_test.dart)、[冒烟脚本](tool/smoke_check.dart) |

数据流、状态管理及离线边界见[移动端实现说明](docs/mobile-engineering.md)。

## 运行

准备 Flutter `>=3.44.0` / Dart `>=3.12.0`、JDK 17 和 Android SDK。Android 最低版本为 API 26，依赖版本以 [pubspec.yaml](pubspec.yaml)和锁文件为准。

```sh
flutter pub get
```

复制 `config/app_config.example.json` 为 `config/app_config.json`，配置模型与智能体地址，再运行：

```sh
flutter run --dart-define-from-file=config/app_config.json
```

对话服务在 `agent/` 内运行：

```sh
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 0.0.0.0 --port 8787
```

服务启动前按 [agent/README.md](agent/README.md)配置本机 `.env`。完整环境说明和真机连接方式见[开发与运行说明](docs/development.md)。

## 数据与联网边界

| 能力 | 边界 |
| --- | --- |
| 单词列表、编辑、删除与复习 | 使用设备本地 SQLite |
| ML Kit 文字识别 | 在本机处理图片 |
| 当前对话入口 | 向配置的智能体服务发送文本、候选词等上下文；开启视觉能力时还会发送图片 |
| 音标补全 | 开启时访问外部词典，失败后跳过 |

当前 `agentAllowVision` 默认开启。若只允许发送 OCR 文本，可在 [app_config.dart](lib/core/app_config.dart)中将 `_codeAllowVision` 改为 `false` 后重新构建。编译期注入不会使 API Key 在安装包中成为安全秘密；个人模型凭证仅用于受控开发环境，正式分发应由服务端保管模型密钥。

## 检查与文档

```sh
flutter analyze
flutter test
dart run tool/smoke_check.dart
```

- [移动端实现说明](docs/mobile-engineering.md)：页面状态、数据流和服务边界。
- [开发与运行说明](docs/development.md)：完整配置、构建与排错。
- [产品与技术设计](docs/01-产品与技术设计.md)、[Android Studio 真机运行](docs/02-AndroidStudio真机运行.md)：原有设计与实施文档，历史方案以当前代码为准。

项目用于学习与自用，未附开源许可证；复用前请联系作者。
