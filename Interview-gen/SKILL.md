1. 读取 ./知识点.json 文件
2. 找出所有 priority 为 "T0" 的一级分类（如：Go语言、后端架构、AI Native Software Engineering、AI Agent、系统设计、通用面试题）
3. 对于每个 T0 一级分类，递归提取其下所有 priority 为 "T0" 或 "T1" 的 topics（优先 T0，T0 不足时补充 T1）
4. 从每个 T0 一级分类的 topics 中**各自独立地**随机抽取 1-3 个 topic（确保每个分类都有代表）
5. 针对每个抽中的 topic，生成高质量的面试题（题型由你决定：单选、多选、简答、场景设计、代码分析、系统设计等）
6. 每个面试题必须包含：
   - 完整的题目描述
   - 标准答案（需要你严格自检，确保答案准确无误）
   - 详细的解析说明，帮助我直观理解和学习
7. 所有面试题需要是当前最热门的面试方向，能够高质量提升面试通过率

**最终将所有生成的面试题输出到飞书文档（DocxXML 格式）：**
1. 使用 lark-cli 创建飞书文档，使用 XML 格式（DocxXML），保存到飞书云空间的 "面试题" 文件夹下（folder_token: EnRCfhplNl6KfDdMwsec4ryNnGg）
2. 文档标题：面试题_YYYYMMDD（当前日期）
3. 文档开头包含：生成日期、抽取的 topics 列表
4. 按子类别分组，每个 topic 下展示面试题、答案、解析
5. 使用飞书文档的 XML 格式标签（参考 lark-doc-xml.md），包括：
   - title, h1-h3 用于标题
   - p 用于正文
   - pre + code 用于代码块（指定 lang 属性）
   - callout 用于高亮提示
   - table 用于对比表格
   - ul/ol 用于列表
6. 并把生成的文档链接通过飞书消息发送给用户

创建文档的命令示例：
```bash
lark-cli docs +create --api-version v2 --parent-token EnRCfhplNl6KfDdMwsec4ryNnGg --content '<title>面试题_20260518</title><p>内容</p>'
```
注意：
- 答案必须经过严格自检，不能产生错误信息
- 解析要详细，让我能够真正理解知识点
- 题目质量要高，贴合当前面试热点
- 确保每个 T0 分类都有覆盖，不要遗漏