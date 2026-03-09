# 需求分析：增强变量池 (Enhanced Variable Pool)

## 需求来源
- 需求文档/PRD/用户故事：
  - `dify/enhanced_object_system_proposal.md` - 增强对象系统提案
  - `dify/enhanced_variable_pool.py` - 增强变量池实现代码
  - `dify/enhanced_variable_structure.py` - 增强变量结构定义

## 功能与可测项拆解

### 1. EnhancedVariablePool 类

#### 1.1 add_nested_variable() - 添加嵌套变量
- 验证值是否符合 NestedVariableDefinition 定义
- 创建对应的 Segment 并添加到变量池
- 测试场景：
  - 添加简单类型变量 (string, integer, number, boolean)
  - 添加嵌套对象类型变量
  - 添加数组类型变量
  - 添加数组对象类型变量 (带子字段验证)

#### 1.2 get_nested_value() - 获取嵌套变量值
- 支持 nested_path 参数，如 'user.profile.name'
- 测试场景：
  - 获取根变量值（无 nested_path）
  - 获取一级嵌套变量值
  - 获取多级嵌套变量值
  - 获取不存在的变量值（应返回 None）

#### 1.3 set_nested_value() - 设置嵌套变量值
- 深拷贝对象以保持不可变性
- 动态创建嵌套路径
- 测试场景：
  - 设置已存在路径的值
  - 创建新的嵌套路径
  - 设置到非 ObjectSegment 类型变量（应返回 False）
  - 在非字典类型上继续嵌套（应返回 False）

#### 1.4 merge_nested_objects() - 合并嵌套对象
- 支持 shallow 和 deep 两种合并策略
- 测试场景：
  - 深度合并 (merge_strategy="deep")
  - 浅合并 (merge_strategy="shallow")
  - 合并多个 ObjectSegment
  - 合并非 ObjectSegment 类型（应忽略）

#### 1.5 validate_nested_structure() - 验证嵌套结构
- 返回验证结果字典
- 测试场景：
  - 验证符合定义的嵌套结构
  - 验证不符合定义的嵌套结构
  - 验证不存在的变量

#### 1.6 内部方法测试
- _validate_nested_value() - 类型验证和子字段验证
- _create_nested_segment() - 段创建
- _deep_merge() - 深度合并算法
- _validate_segment_structure() - 段结构验证

### 2. EnhancedVariableTemplateParser 类

#### 2.1 extract_nested_selectors() - 提取嵌套选择器
- 正则匹配模板中的嵌套变量
- 测试场景：
  - 提取单级嵌套选择器
  - 提取多级嵌套选择器
  - 无嵌套变量的模板
  - 多个嵌套变量

#### 2.2 format_with_nested_variables() - 模板格式化
- 使用嵌套变量替换模板占位符
- 测试场景：
  - 正常格式化替换
  - 变量不存在时保留原始占位符

### 3. 嵌套变量类型验证

| 类型 | 测试场景 |
|------|----------|
| STRING | 字符串类型验证 |
| INTEGER | 整数类型验证 |
| NUMBER | 数字类型验证 (int/float) |
| BOOLEAN | 布尔类型验证 |
| OBJECT | 对象类型 + 子字段验证 |
| ARRAY | 数组类型验证 |
| ARRAY_STRING | 字符串数组验证 |
| ARRAY_INTEGER | 整数数组验证 |
| ARRAY_NUMBER | 数字数组验证 |
| ARRAY_OBJECT | 对象数组 + 子字段验证 |
| ARRAY_BOOLEAN | 布尔数组验证 |
| FILE | 文件类型验证 |
| ARRAY_FILE | 文件数组验证 |

## 边界与异常

### 关键边界条件
- 嵌套路径最大深度：代码中正则允许最多 10 级嵌套
- 变量名长度：1-50 字符
- 嵌套路径每级长度：0-100 字符
- 空数组/对象处理
- 空值 (None) 处理

### 异常输入处理
- 类型不匹配：应抛出 ValueError
- 必填字段缺失：应抛出 ValueError
- 路径中的值不是字典：set_nested_value 返回 False
- 变量不存在：get_nested_value 返回 None

### 依赖条件
- 依赖 core.variables.segments 模块的 Segment, ObjectSegment, ArraySegment
- 依赖 factories.variable_factory 模块
- 依赖 enhanced_variable_structure.NestedVariableType

## 待澄清项

1. **性能要求**：嵌套操作是否有性能基准要求？
2. **向后兼容性**：是否需要与原有 VariablePool 完全兼容？
3. **错误处理规范**：所有错误是否统一抛出异常还是部分返回 False？
4. **模板变量命名规则**：正则表达式规则是否需要文档化？
5. **日志需求**：是否需要添加详细日志便于调试？
