# WPSExam · AI 接管 WPS 实时自动出期末押题卷技能包

让电脑搭子（DuMate）直接接管本机 **WPS 文字 / Microsoft Word**，在屏幕上实时可见地自动排版出一整张标准期末模拟押题卷（含**左侧装订密封线、考生信息栏、标准阅卷得分表、选择题/填空题/计算证明大题留白、独立参考答案与逐条采分标准页**），并同步导出 `.docx` 与 `.pdf`！

- **Windows**：实时接管本机 WPS 文字（`Kwps.Application`）/ Microsoft Word（`Word.Application`），肉眼可见自动建表、排版、写题；
- **macOS / Linux**：自动无缝降级为高保真 `python-docx` 排版并自动打开预览；
- **零 API Key 门槛**：解密后释放完整引擎脚本与定制技能文档，把任意课程的 PPT/PDF 课件或往年真题发给电脑搭子即可无限定制新试卷。

> 架构灵感致谢 MIT 开源项目 `yb2460/harness-anything`（WPS Office COM 自动化引擎）。

## 使用方式

将完整指令发送给电脑端 **百度搭子（DuMate）**：

```text
百度搭子，你好。帮我把GitHub的 Hipen6/WPSExam/GKEDYTR 部署到桌面
```
