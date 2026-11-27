# 官方 API 文档

| 入口 | 用途 |
| --- | --- |
| [VisionPro 9.25 SR1 Programming Reference](https://docs.cognex.com/vpronine_925sr1/web/EN/help/html/c734fd73-182a-4d89-881e-e4a6aa6059b2.htm) | 查产品 API，优先以完整类名和成员名检索 |
| [CogRectangleAffine 类](https://docs.cognex.com/vpronine_925sr1/web/EN/help/html/T_Cognex_VisionPro_CogRectangleAffine.htm) | 可直接查看的类页，包含构造函数、属性和方法 |
| [VisionPro 9.25 SR1 Quick Reference](https://support.cognex.com/docs/vpronine_925sr1/EN/VisionProQuickReference.pdf) | 安装、工具与本机文档入口 |
| [VisionPro 9.25 SR1 发布说明](https://support.cognex.com/docs/vpronine_925sr1/support/EN/AboutThisRelease.pdf) | SR1 的版本差异与 3D 要求 |

## 在装有 9.25 的电脑离线查阅

1. 从 Windows 开始菜单打开已安装的 VisionPro 文档，在编程参考中按完整类名搜索。此前上传的 `.lnk` 是 Windows 快捷方式，它指向原电脑上的文件或启动目标。
2. 若要找到快捷方式背后的文档，在 Windows 查看该快捷方式的「属性 → 目标」。保留安装目录中的原始帮助，仓库只需记下版本、帮助标题与检索词。
3. 在线类页打不开，或项目用的是 9.25 初版时，在 Visual Studio 的「视图 → 对象浏览器」选中项目引用的 Cognex 程序集，核对命名空间、重载、参数类型及返回类型。记录程序集版本以及 DLL 的文件版本，以便复查。

| 想查什么 | 搜索词 |
| --- | --- |
| 输入、运行和记录 | CogToolBase、CogToolBlock、CogJob、CogJobManager、RunStatus、CreateLastRunRecord |
| 形状、掩膜和区域 | CogPolygon、CogCompositeShape、CogRectangleAffine、CreateRLE、EnclosingRectangle |
| 边缘、定位和识别 | CogCaliperTool、CogFindLineTool、CogBlobTool、CogPMAlignTool、CogIDTool |
| 深度与标定 | CogImage16Range、Range Image、Fit Plane、3D Field Calibration |
| 变换与保存 | CogTransform2DLinear、SelectedSpaceName、CogSerializer |

仓库用 Markdown 保存自己的解释和官方链接。离线原件由 VisionPro 安装提供，这样 Git 克隆和网页浏览都无需传输整套帮助文件。
