# 智学题库 SMART STUDY（Android 源码工程）

这是智学题库 Android 原生应用的第一阶段工程骨架，使用 Kotlin + Jetpack Compose。

## 当前包含
- 安卓手机底部导航
- 大屏/平板 Navigation Rail 导航
- 基于窗口宽度的响应式布局切换（宽度达到 700dp 使用大屏导航）
- 小学、初中、高中学段选择
- 学科入口
- 全国中考真题、高考真题入口
- 模拟考试入口
- 演示答题流程、选择答案、提交和解析
- GitHub Actions APK 构建工作流

## 当前尚未完成
本工程不是已经装载全国真题的完整商业题库。当前仅包含少量演示题，用于验证基础答题界面。以下功能需要后续开发：
- Room 本地数据库和学习记录持久化
- 完整五种刷题模式及随机抽题算法
- 自动组卷、考试计时、完整评分报告
- 错题自动收集、收藏夹
- 真题 PDF/题目/答案/解析导入工具
- 授权题库数据及版本管理
- 教材版本、地区和知识点映射
- 平板多栏细化布局、横竖屏专项测试
- 数据备份恢复、无障碍和字体缩放测试

## 使用 Android Studio 打开
1. 解压本项目。
2. Android Studio 选择 Open，打开包含 `settings.gradle.kts` 的项目目录。
3. 安装 JDK 17 与 Android SDK Platform 35。
4. 等待 Gradle Sync 完成。
5. 选择 `app` 配置，运行到安卓手机或平板。
6. 生成 APK：Build > Build Bundle(s) / APK(s) > Build APK(s)。

## GitHub Actions
将整个工程上传到 GitHub 仓库的根目录，在 Actions 中运行 `Build ZhiXue APK`。成功后下载名为 `zhixue-tiku-debug-apk` 的 artifact。

## 兼容性
- minSdk 24（Android 7.0）
- compileSdk / targetSdk 35
- JDK 17
- Kotlin 2.1.10
- Android Gradle Plugin 8.9.2

## 重要
- 题库内容必须来自原创、授权或明确允许使用的来源。
- “历年真题”入口目前是功能占位，不代表已包含对应年份的官方试卷。
- 当前构建工作流尚未在用户的 GitHub 仓库实测；首次构建如遇依赖或 SDK 环境问题，需要根据 Actions 日志修正。
