## Why

为 Dify 添加更完善的暗黑风格主题。当前 Dify 已具备基础的暗黑模式支持，但在视觉细节、色彩对比度、组件一致性等方面仍有提升空间。暗黑模式可以减少用户眼睛疲劳，提升夜间使用体验，特别是在长时间使用 Dify 构建 AI 应用时尤为重要。

## What Changes

- 优化暗黑主题的色彩方案，提升对比度和可读性
- 补充暗黑模式下缺失的 CSS 变量覆盖
- 修复暗黑模式下的视觉不一致问题（如边框、阴影、背景色）
- 改进特定组件在暗黑模式下的显示效果
- 确保主题切换的过渡动画流畅

## Capabilities

### New Capabilities
- `dark-theme-enhancement`: 对现有暗黑主题的全面增强，包括色彩、对比度、组件样式等

### Modified Capabilities
- (无)

## Impact

- 影响前端组件样式 (`dify/web/themes/`)
- 影响 Tailwind 主题配置 (`dify/web/tailwind-theme-var-define.ts`)
- 影响全局 CSS 变量定义
- 不涉及后端 API 变更
