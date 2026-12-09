# 64Gram keyword-filter edition (cloud build)

64Gram 1.2.14/1.2.15 及后续版本 + **关键词屏蔽功能** 的 GitHub Actions 自动构建仓库。
本机不需要任何编译环境，构建全部在 GitHub 云端完成。

## 功能

- 右键消息（或选中文本）→「关键词屏蔽」，支持正则表达式 / 忽略大小写
- 确认后 2 秒判定：点确认仅当前频道生效，超时全局生效
- 设置界面第一项管理入口：手动添加 / 编辑 / 删除规则，全局 / 频道切换页
- 本地过滤，规则存 `TelegramForcePortable/tdata/keyword_filter.json`

## 自动更新

`.github/workflows/build.yml`：

- **每周一 UTC 20:17** 定时检查上游 [TDesktop-x64/tdesktop](https://github.com/TDesktop-x64/tdesktop) 最新 Release
- 有新版本 → 自动 checkout 上游 tag → 应用 `patches/keyword-filter.patch` → 云端编译 Release
- 产物挂到本仓库 Releases（tag 形如 `kw-v1.2.15`），也可从 Actions run 的 Artifacts 下载

手动触发：Actions → Build 64Gram keyword-filter edition → Run workflow
（可选填 upstream_ref 指定 tag，force 强制重编）

## 构建

- 复用官方仓库自带构建流水线（prepare/win.bat 现编全部依赖，含官方 Rust 组件）
- `-D TDESKTOP_API_TEST=ON`（官方公开测试凭据）
- `-D DESKTOP_APP_DISABLE_AUTOUPDATE=ON`（自编译版关闭官方自动更新）

## 补丁维护

`patches/keyword-filter.patch` 基于 `git diff` 生成，覆盖文件：

- `Telegram/SourceFiles/keyword_filter/*`（功能主体：匹配、存储、弹窗 UI）
- `history_view_message.h/.cpp`（渲染层 isHidden 过滤）
- `history_view_context_menu.cpp`（右键菜单入口）
- `settings_main.cpp`（设置界面入口）
- `Telegram/CMakeLists.txt`（源文件注册）

上游 API 变化导致 patch apply 或编译失败时，重新生成补丁：
在修改过的源码树执行 `git diff -- <上述路径> > patches/keyword-filter.patch` 后推回本仓库。
