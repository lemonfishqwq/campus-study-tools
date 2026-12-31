# Campus Study Tools · 高校网课学习辅助工具合集

> 开源、免费、不含任何个人账号信息与硬编码密钥；各子项目均在本地目录独立维护，请严格遵守各自子目录的开源协议与免责声明。

## 包含项目

| 子目录 | 适用平台 | 当前版本 | 核心能力 | 快速入口 | 开源协议 |
| --- | --- | --- | --- | --- | --- |
| `tsinghuaelt-new-practice/` | 清华社英语在线新版（`tsinghuaelt.com`） | **v1.4.1** | 客观题批处理、主观填空/简答/写作自动填答、视频记录、VMIC 虚拟麦克风全自动口语挂机连刷（适配 ESM 驰声引擎） | [给同学的使用说明](./tsinghuaelt-new-practice/给同学的使用说明.md) | GPL-3.0 |
| `yuketang-helper/` | 雨课堂（`yuketang.cn`） | **v3.1.0** | 自动播放视频、跳过已完成、可选接入 OpenAI 兼容模型自动答题 | [使用说明](./yuketang-helper/README.md) | GPL-3.0 |
| `zhihuishu-exam-helper/` | 智慧树 / 在线学堂单元测试（Windows） | **v0.4.0** | 基于 Windows UI Automation 读题、多模态模型看图作答、答题卡复核（**不自动提交**，需人工确认） | [README](./zhihuishu-exam-helper/README.md) | MIT |

---

## 快速使用

1. **清华社英语在线**：建议直接从本仓库 **Releases** 下载打包好的整合包，或进入 [`tsinghuaelt-new-practice/`](./tsinghuaelt-new-practice/) 按 `给同学的使用说明.md` 安装油猴脚本与 `vmic-extension` 扩展。
2. **雨课堂**：安装 Tampermonkey（Edge 需开启“允许用户脚本”），导入 [`yuketang-helper/yuketang-clean-3.1.0.user.js`](./yuketang-helper/yuketang-clean-3.1.0.user.js)。
3. **智慧树单元测试**：下载 [`zhihuishu-exam-helper/`](./zhihuishu-exam-helper/) 文件夹，在 Windows 下双击 `启动.cmd`。

---

## 免责与许可

- 本合集仅供个人学习辅助、无障碍与自动化技术研究使用；严禁用于商业倒卖、代刷或违反平台规则的用途。
- 各子项目遵循各自目录中的原始 `LICENSE` 与 `THIRD_PARTY_NOTICES.md` 声明（`tsinghuaelt-new-practice` 与 `yuketang-helper` 遵循 GPL-3.0，`zhihuishu-exam-helper` 遵循 MIT）。
