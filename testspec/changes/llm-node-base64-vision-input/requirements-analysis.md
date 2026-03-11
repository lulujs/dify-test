# 需求分析：LLM 节点 Base64 视觉输入

## 需求来源
- 需求文档/PRD/用户故事：`dify/.kiro/specs/llm-node-base64-vision-input/requirements.md`

## 功能与可测项拆解

### Requirement 1: 支持 Base64 字符串输入配置
- 前端提供 base64 字符串输入选项
- 选择 base64 字符串输入模式时显示变量选择器
- 保存 base64 输入配置到节点数据中

### Requirement 2: Base64 字符串验证
- 验证 base64 字符串格式有效性
- 验证解码后是否为有效图片格式（JPEG, PNG, GIF, WEBP）
- 验证失败时抛出描述性错误信息
- 正确解析 data URI scheme 前缀（如 data:image/png;base64,xxx）

### Requirement 3: Base64 到 File 对象转换
- base64 验证通过后转换为 File 对象
- 正确设置文件类型（image/jpeg, image/png 等）
- 生成唯一文件标识符
- File 对象存储到文件系统

### Requirement 4: 集成到现有视觉输入流程
- LLM 节点执行时从变量池获取 base64 字符串变量
- 验证并转换为 File 对象
- 将转换后的 File 对象合并到文件列表
- 与其他文件一起处理构建提示消息

### Requirement 5: 错误处理和日志记录
- base64 验证失败时记录详细错误日志
- base64 转换失败时记录失败原因和输入数据摘要
- 异常返回用户友好的错误消息
- 成功处理时记录文件数量和大小

### Requirement 6: 前端用户界面
- 启用视觉输入时显示输入模式选择（文件变量 / Base64 字符串）
- 选择 Base64 字符串模式时显示提示文案
- 提供变量选择器组件
- 配置保存时序列化到节点配置

### Requirement 7: 向后兼容性
- 加载旧版本工作流配置时正确识别文件变量输入模式
- 新旧配置共存时正确处理两种输入模式
- 未配置 base64 输入时保持原有文件变量处理逻辑

## 边界与异常

### 边界条件
- 空 base64 字符串
- 超大 base64 字符串（内存限制）
- 包含非法字符的 base64 字符串
- 支持的图片格式边界：JPEG, PNG, GIF, WEBP
- data URI scheme 变体：data:image/jpeg;base64, / data:image/png;base64,

### 异常输入
- 非 base64 编码的字符串
- 非图片数据的 base64 解码结果
- 损坏的图片数据
- 变量值为 null/undefined
- 变量类型不是字符串

### 依赖条件
- 变量池中变量存在性
- 文件系统存储空间
- 现有文件处理模块可用性

## 待澄清项
- base64 字符串的最大长度限制是多少？
- 是否支持除 JPEG, PNG, GIF, WEBP 之外的其他图片格式（如 BMP, TIFF）？
- base64 输入与文件变量输入的优先级如何处理？
- 是否需要支持 base64 字符串的压缩或优化？
