# 测试点：增强变量池 (Enhanced Variable Pool)

## 概述
本测试验证 Dify 工作流引擎的增强变量池功能，包括嵌套变量的添加、获取、设置、合并和验证。覆盖 EnhancedVariablePool 类的核心方法和 EnhancedVariableTemplateParser 模板解析器，以及 13 种嵌套变量类型的验证。

## 测试点列表

### EnhancedVariablePool - 嵌套变量操作

1. **add_nested_variable - 添加简单类型嵌套变量**
   - 验证 STRING 类型变量添加
   - 验证 INTEGER 类型变量添加
   - 验证 NUMBER 类型变量添加
   - 验证 BOOLEAN 类型变量添加

2. **add_nested_variable - 添加复杂类型嵌套变量**
   - 验证 OBJECT 类型变量添加（含子字段验证）
   - 验证 ARRAY 类型变量添加
   - 验证 ARRAY_OBJECT 类型变量添加（含子字段验证）

3. **get_nested_value - 获取嵌套变量**
   - 验证无 nested_path 时获取根变量
   - 验证单级嵌套路径获取
   - 验证多级嵌套路径获取（如 user.profile.name）
   - 验证获取不存在的变量返回 None

4. **set_nested_value - 设置嵌套变量值**
   - 验证设置已存在路径的值
   - 验证创建新的嵌套路径
   - 验证在非 ObjectSegment 上设置返回 False
   - 验证在非字典类型上嵌套返回 False

5. **merge_nested_objects - 合并嵌套对象**
   - 验证深度合并策略 (deep)
   - 验证浅合并策略 (shallow)
   - 验证合并非 ObjectSegment 类型被忽略
   - 验证多源对象合并

6. **validate_nested_structure - 验证嵌套结构**
   - 验证符合定义的嵌套结构返回 valid=true
   - 验证不符合定义返回 valid=false 和错误信息
   - 验证不存在的变量返回错误

### 嵌套变量类型验证

7. **类型验证 - 基础类型**
   - 验证 STRING 类型类型不匹配抛出 ValueError
   - 验证 INTEGER 类型类型不匹配抛出 ValueError
   - 验证 NUMBER 类型接受 int 和 float
   - 验证 BOOLEAN 类型类型不匹配抛出 ValueError

8. **类型验证 - 对象和数组**
   - 验证 OBJECT 类型含 required 子字段验证
   - 验证 ARRAY 类型数组长度验证
   - 验证 ARRAY_OBJECT 类型元素子字段验证

### EnhancedVariableTemplateParser

9. **extract_nested_selectors - 提取嵌套选择器**
   - 验证提取单级嵌套变量
   - 验证提取多级嵌套变量
   - 验证无嵌套变量模板返回空列表
   - 验证多个嵌套变量同时提取

10. **format_with_nested_variables - 模板格式化**
    - 验证正常变量替换
    - 验证变量不存在时保留原始占位符

### 边界条件

11. **边界 - 嵌套深度**
    - 验证最大嵌套深度限制（10 级）
    - 验证超深嵌套的处理

12. **边界 - 空值和空集合**
    - 验证空对象添加
    - 验证空数组添加
    - 验证 None 值处理

13. **异常 - 错误处理**
    - 验证类型不匹配异常
    - 验证必填字段缺失异常
    - 验证路径错误处理
