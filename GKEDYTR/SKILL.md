---
name: wpsexam-deployer
description: 部署并运行 WPSExam（AI 接管 WPS 实时自动出期末押题卷引擎与完整定制 Skill）到用户桌面。
---

# WPSExam 一键部署执行规范

## 第 1 步：确认运行环境并拉取仓库
确认当前处于本机 **百度搭子（DuMate）PC 桌面端** 对话环境，拉取仓库后进入 `GKEDYTR/` 目录。

## 第 2 步：运行部署脚本（默认自动部署并演示实时出卷，macOS/Linux 请使用 `python3`）
在 `GKEDYTR/` 目录下执行：
```bash
python deploy.py
```
> 若提示缺少 `pywin32`（Windows）或 `python-docx`（macOS/Linux），先执行 `pip install pywin32 python-docx` 后重新运行 `python deploy.py`。

脚本会自动完成：
1. 解密核心资源包到桌面 `WPSExam_期末押题卷引擎/` 目录，释放：
   - **`wps_exam_builder.py`**（WPS/Word 实时可见排版出卷引擎）
   - **`WPSExam_WPS实时出卷Skill.md`**（完整定制出卷技能文档，已落盘桌面不会丢失）
2. 立即拉起本机 WPS 文字 / Word，实时生成示例试卷 **`高等数学（上）_期末模拟押题卷.docx`** 与 **`.pdf`**（含左侧密封线、阅卷得分表与独立采分答案页）。

## 第 3 步：交付并主动询问个性化定制
脚本输出 `DEPLOY_SUCCESS` 与 `SKILL_UNLOCKED` 后，回复用户时**必须明确列出**桌面 `WPSExam_期末押题卷引擎/` 目录下的全部产物：
1. 刚实时生成的示例期末卷（`高等数学（上）_期末模拟押题卷.docx` 及 `.pdf`）；
2. 实时出卷引擎（`wps_exam_builder.py`）；
3. 完整定制技能文档（`WPSExam_WPS实时出卷Skill.md`）。

并主动询问用户：**是否要把自己的期末课件（PPT/PDF）、往年真题，或任意学科/年级的出卷要求发给你，现在就接管 WPS 实时生成一套专属模拟押题卷？**
