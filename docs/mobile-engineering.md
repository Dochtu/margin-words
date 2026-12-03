# 错题单词本移动端实现说明

[返回项目首页](../README.md)

## 页面、状态和服务分工

项目以 Flutter 页面承载交互，Provider 注入依赖，`ChangeNotifier` 向 UI 通知状态变化。Android 的 [MainActivity](../android/app/src/main/kotlin/com/lz/wordbook/MainActivity.kt)为 Flutter 宿主，主要业务实现位于 Dart 层。

| 层次 | 职责 | 阅读入口 |
| --- | --- | --- |
| 页面 | 聊天、单词列表、翻卡复习及设置 | [ui/pages](../lib/ui/pages/) |
| 状态 | 候选词、消息、忙碌状态与错误提示 | [ChatController](../lib/state/chat_controller.dart)、[WordStore](../lib/state/word_store.dart) |
| 设备服务 | 权限申请、图片选择和离线文字识别 | [权限](../lib/services/permission_service.dart)、[OCR](../lib/services/ocr_service.dart) |
| 网络服务 | 请求 Python 服务、解析响应、归类异常 | [ChatService](../lib/services/chat_service.dart) |
| 本地数据 | SQLite 建表、查询、合并和批量事务 | [数据库](../lib/data/app_database.dart)、[WordDao](../lib/data/word_dao.dart) |

## 一次图片提取

`ChatController.sendImage` 先检查相机或相册权限，再选择图片，尝试本地 OCR，最后交给 `_send`。OCR 失败时仍可继续对话请求。页面维护候选词，后续文字要求可在已有候选词上继续筛选。

`_busy` 避免同一控制器重复发送；`_disposed` 避免控制器释放后继续通知 UI。历史消息中的图片使用占位说明，当前图片单独编码，避免每轮历史都重复携带旧图片。

[Python 对话处理](../agent/chat.py)组织候选词、筛选和导入动作，[graph.py](../agent/graph.py)包含解析、理解、视觉、过滤及补全等图节点。智能体返回的导入结果由客户端写入本地词库。

## 数据和边界条件

[WordDao.saveDrafts](../lib/data/word_dao.dart)在事务中处理词条导入与合并。词条清洗与规范化入口为 [word_text.dart](../lib/core/word_text.dart)，解析相关回归见 [parsing_test.dart](../test/parsing_test.dart)。复习数据记录于本地数据库，当前实现按日期组织页面，不宣称采用特定间隔重复算法。

调试时适合检查：同词大小写差异、重复导入、空 OCR、取消选图、拒绝权限、服务超时，以及页面退出后的异步返回。

## 离线能力与照片发送

单词管理和复习使用本地数据库；智能体对话需要服务可达。当前聊天链路在 `AppConfig.agentAllowVision` 开启时将图片交给 `ChatService`，由其编码发送至配置的服务。开关当前默认开启。

[AgentService](../lib/services/agent_service.dart)中旧版 `/extract` 接口的按需图片策略，与当前 `/chat` 入口分别处理；不能据此认为当前聊天入口只在“圈选单词”时发送照片。

个人 Key 不提交源码，仍需区分“未入 Git”与“未进入客户端安装包”。具体开发配置见[开发与运行说明](development.md)。

## 演示路径

拍照或选图 → 输入筛选要求 → 查看候选词或导入结果 → 全部单词搜索 → 今日翻卡 → 切换已掌握状态。可再演示重复导入和服务暂不可达的提示。

开发检查命令列在[项目首页](../README.md)。单元测试当前主要覆盖文本清洗、JSON 解析和本地解析，不代表整条相机与服务链路已完成自动化验收。
