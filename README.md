<a name="专利附图-gpt--r21-受控试用版"></a>

# 专利附图助手 · Dify 工程预览

有了技术交底，先核对每张图来自哪里、哪些关系还需要确认。这里提供 **R21 的 Dify 插件和 Chatflow**，用于生成和复核工程参考图。

**[安装 R21（0.3.9）](#安装)** · [查看配套流程](chatflows/patent-drawing-r21.yml) · [查看验证范围](#验证与使用范围)

## 先选合适的操作

- **确认来源**　先用「预览」，对照交底中的部件和图号。来源未明时，保留疑问，先不要补画未知结构。
- **只要已保存的图**　选择「导出已完成」，检查图号和文件是否齐全。
- **需要说明部件关系**　满足复审条件后，选择「导出工程示意」。交接时区分原图与关系示意，保留 `filing_ready=false`。

收到文件后，对照原图检查引线、箭头、标号和未要求改动的区域，再按实际打印尺寸看一次。工程示意仍需专业复核。

只需转换工程图，可以看 [DWG 转 PDF](https://github.com/Tina-patentpro/oasisi-dwg-to-pdf)。单张参考图的文字修改另见[单图编辑插件](https://github.com/Tina-patentpro/oasisintwrite_image_editor)，它使用外部模型。

## 安装

**本页使用 [`dist/r21.signed.difypkg`](dist/r21.signed.difypkg)，插件版本为 `0.3.9`。** 包内 README 的 `0.3.8` 文件名属于旧版，不适用于 R21。

本仓库提供可移植构建。实例按签名包内容对应的插件 UID 识别。请在获准的隔离环境中使用虚构或允许公开的材料，先核对数据去向和可能产生的费用。

1. 用 `shasum -a 256 -c SHA256SUMS` 按[校验清单](SHA256SUMS)核对安装包、验签公钥和 Chatflow。
2. 在 Dify 安装 [R21 签名插件](dist/r21.signed.difypkg)。由管理员按实例的插件签名策略核对 [验签公钥](dist/signing-public-key.pem)。
3. 导入 [R21 Chatflow](chatflows/patent-drawing-r21.yml)，将五个工具节点绑定到该插件和目标工作区的工具凭据。凭据在目标实例内配置。
4. 在验证草稿中上传虚构交底，通过「预览」确认来源。操作员登记受限引导，并核对来源和复审记录均匹配后，可使用「导出工程示意」。需要仅导出已保存实际图件时，使用「导出已完成」。

模型执行由目标实例的私有策略控制。试用验证采用关闭模型执行的隔离工作区。[插件历史说明](plugin/README.md)仅供查阅旧版本的配置背景。现有签名包保持原样，源码目录的 README 已另加版本说明。

## 验证与使用范围

2026-11-10 的 Dify 隔离实例验证使用本地封存的 R21 安装包，核对了 84 个运行文件并执行 5 项原生检查。3 项成功，2 项按预期拒绝，图像、文本和视觉模型调用均为 0。可移植构建只替换规则目录中的案例来源路径字段，并将 DSL 绑定到重建后的插件 UID。本仓库的签名包已通过验签和离线检查，原生验证记录归属于本地封存包。

工程示意导出可将已保存原图与经复审的关系示意一并返回。完整版本和实际空间图的验收状态由工作区独立记录。

正式定稿仍要求实际空间图、整套关联修改、最终同版三案验证以及专业和用户验收。工程示意产物的清单保留 `filing_ready=false`。原始交底、个案图件与原始测试记录单独归档。

**复用范围**　[字体许可](plugin/_assets/NotoSansSC-OFL.txt)适用于随附字体。项目根目录未附统一的项目许可正文，复制或分发插件、流程及安装包前，请分别向维护者确认。

<a name="源码与构建"></a>

<details>
<summary><strong>查看源码和构建要求</strong></summary>

- [插件源码](plugin/) 的 84 个运行文件来自同一签名包，并逐项校验。
- [Chatflow 构建器](chatflows/build_quality_chatflow.py) 生成可导入的 DSL，可用 `--uid` 绑定指定插件内容身份。
- 在 `plugin/` 中使用 Python 3.12。安装 `requirements.txt` 和 pytest 后，可运行 `python -m pytest -q tests` 执行随包的离线检查。
- 使用 Dify 官方 CLI 构建插件，命令为 `python tools/package_plugin.py --cli <Dify CLI 路径> --output <安装包路径>`。

</details>

---

[绿洲慧写主页](https://github.com/Tina-patentpro) · [发明人练习](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/inventor-handoff.md) · [反馈问题](https://github.com/Tina-patentpro/oasis-patent-drawing-dify/issues)

公开反馈请只用虚构材料。不要上传未公开发明、客户文件、凭据或含个人信息的日志。
