# 官方 API 文档

## 下载 VisionPro 9.25 中文帮助

[下载 VisionPro.Documentation.chm](https://github.com/banzhongyuan80-gif/Personal-Knowledge-Base/releases/download/visionpro-9.25-docs/VisionPro.Documentation.chm)（约 130 MiB）。换电脑后，登录有仓库权限的 GitHub 账号即可下载。在 Windows 上打开 CHM 后可搜索 API 类及成员，无需安装 VisionPro。

SHA-256：`f4f124b71f345bfe5a1aeda0a557e6bf65017c3da133717148191a2c1822f565`

## Cognex 在线资料

| 在线入口 | 版本与用途 |
| --- | --- |
| [Cognex 在线 API 目录](https://docs.cognex.com/vpro_0x091600/web/EN/help/) | **9.22**。已用浏览器打开。展开左侧 Programming Reference 查命名空间和类，可参考通用 API。 |
| [Cognex VisionPro 产品支持](https://support.cognex.com/en/products/visionpro) | 官方产品资料入口。查下载和说明时，先核对页面标明的版本。 |
| [Cognex 发布说明](https://support.cognex.com/docs/vpronine_925sr1/support/EN/AboutThisRelease.pdf) | **9.25 SR1**。用于查版本变更与运行环境要求。 |

截至 2026-11-27，原先的 9.25 SR1 Programming Reference 直链在浏览器里返回 404。完整的 9.25 初版和 9.25 SR1 在线 API 目录目前均未找到可用入口。网上搜到一个页面标题时，打开后还要看页面是否存在以及版本是否匹配。9.22 可以辅助理解用法，查询 9.25 特定重载、参数或版本差异时，需要 9.25 的版本资料作为依据。

## 从仓库找常用类

| 在查什么 | 知识库笔记 |
| --- | --- |
| 工具基类、区域接口、掩膜 | [API 与自定义工具](../api-and-custom-tools.md) |
| 仿射矩形、角度、坐标空间 | [坐标空间和几何](../coordinate-spaces.md) |
| Blob、定位、卡尺与识码 | [2D 工具与项目排查](../2d-tools.md) |
| ToolBlock、Job、运行记录 | [ToolBlock 与 Job 脚本](../scripts.md) |
| CogImage16Range、标定、平面拟合 | [16 位深度图与平面距离](../depth-and-planes.md) |

| 想查什么 | 搜索词 |
| --- | --- |
| 输入、运行和记录 | CogToolBase、CogToolBlock、CogJob、CogJobManager、RunStatus、CreateLastRunRecord |
| 形状、掩膜和区域 | CogPolygon、CogCompositeShape、CogRectangleAffine、CreateRLE、EnclosingRectangle |
| 边缘、定位和识别 | CogCaliperTool、CogFindLineTool、CogBlobTool、CogPMAlignTool、CogIDTool |
| 深度与标定 | CogImage16Range、Range Image、Fit Plane、3D Field Calibration |
| 变换与保存 | CogTransform2DLinear、SelectedSpaceName、CogSerializer |
