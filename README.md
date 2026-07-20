# Memos AI Sync+ (Custom Fork)

> 🍴 个人定制版 - 修复 UI 显示问题，支持 NVIDIA 自定义模型

## 🎯 修改内容

### v1.0.5-custom (2026-07-20)
- ✅ **修复 UI bug**: 下拉菜单添加 `custom` 选项
- ✅ **优化描述**: 更清晰的模型选择说明
- ✅ **NVIDIA 支持**: 可直接使用 NVIDIA API

### 新增选项
```
⭐ 自定义模型 (NVIDIA/其他)
```

## 📦 安装方法

### 方法 1: BRAT 插件 (推荐)
1. 在 Obsidian 中安装 **BRAT** 插件
2. 添加仓库: `hfly2019/obsidian-memos-ai-sync-plus`
3. 选择 `memos-ai-sync-plus`
4. 点击安装

### 方法 2: 手动安装
1. 下载本仓库
2. 复制 `memos-ai-sync-plus` 文件夹到 Obsidian Vault 的 `.obsidian/plugins/` 目录
3. 在 Obsidian 中启用插件

## 🔧 配置说明

### 使用 NVIDIA API
1. 在插件设置中选择 `⭐ 自定义模型 (NVIDIA/其他)`
2. 填写 Custom Model: `qwen/qwen3.5-397b-a17b`
3. 填写 API Key: `nvapi-xxxx` (在 NVIDIA 官网获取)
4. Base URL: `https://integrate.api.nvidia.com/v1`

### 推荐模型
- **中文场景**: `qwen/qwen3.5-397b-a17b` (397B 参数，中文最强)
- **英文场景**: `meta/llama-3.1-70b-instruct` (70B 参数，快速)
- **轻量场景**: `google/gemma-2-27b-it` (27B 参数，最便宜)

## 🔒 安全提示

**重要**: 安装后需要手动配置 `data.json`：

1. 首次运行插件会自动创建 `data.json`
2. 在插件设置界面配置：
   - Memos API URL
   - Access Token
   - AI API Key
3. **不要**将 `data.json` 提交到 GitHub

## 📝 原始项目

- 原作者：[erbanku](https://github.com/erbanku/obsidian-memos-ai-sync-plus)
- 许可证：MIT

## 🚀 更新策略

- 本 fork **禁用自动更新**
- 手动检查上游更新
- 按需合并新功能

---

**维护者**: Nova 🦞  
**最后更新**: 2026-07-20  
**版本**: 1.0.5-custom
