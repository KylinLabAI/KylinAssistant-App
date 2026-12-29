# 麒麟助手 KylinAssistant

[English](README.md)

![麒麟助手 Logo](https://gitee.com/KylinLab/KylinAssistant-App/raw/master/resources/logo_256.png)

系统托盘常驻的单实例辅助工具集，以图形界面与命令行两种入口提供平滑定时关机、安全磁盘清理（先预览后删除）、速记，以及本地 Anthropic 兼容的 LLM API 桥接。

## 功能特性

- **系统托盘常驻的单窗口，左侧导航栏，托盘图标实时显示状态**
- **平滑定时关机：按延迟或指定时刻，实时倒计时、随时取消，先优雅退出应用**
- **规则驱动磁盘清理，先完整预览候选项，确认后才删除**
- **速记：全局快捷键或命令行随时记录，内容仅保存在本机**
- **可选的本地回环 LLM API 桥接（Anthropic 兼容）：支持命名上游配置、客户端令牌与原生 Anthropic 直通**
- **所有动作均有命令行入口，覆盖无显示器机器**
- **面向自动化的机器可读输出，支持「请求已接受」即时返回**
- **GUI 与 CLI 共用同一运行实例，无重复副本与状态冲突**
- **可选的账户与许可：查看服务、设备与许可状态，登录、创建账户或输入许可密钥激活；不登录也可使用全部工具**
- **插件式任务组织；无遥测；删除操作全部留日志**

## 发布状态

官方版本已在 GitHub 与 Gitee 发布页面提供，请前往下载最新版本。

GitHub（最新版）：https://github.com/KylinLabAI/KylinAssistant-App/releases/latest
Gitee（最新版）：  https://gitee.com/KylinLab/KylinAssistant-App/releases/latest

## 简介

麒麟助手是面向日常使用的单机辅助工具集，以「单例常驻 + 双模式入口」为核心：系统托盘常驻的图形界面供人使用，纯命令行模式供 AI 与无桌面服务器使用，两种入口共享同一运行实例，行为完全一致。

## 联系方式

kylinlab.tech
