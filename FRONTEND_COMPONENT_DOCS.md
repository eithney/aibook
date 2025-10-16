# 前端组件 API 文档

## React 组件文档

### Button 组件

#### 基本用法
```jsx
import { Button } from './components/Button';

function App() {
  return (
    <div>
      <Button>默认按钮</Button>
      <Button variant="primary">主要按钮</Button>
      <Button variant="secondary">次要按钮</Button>
    </div>
  );
}
```

#### Props API

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `variant` | `'primary' \| 'secondary' \| 'danger'` | `'primary'` | 按钮样式变体 |
| `size` | `'small' \| 'medium' \| 'large'` | `'medium'` | 按钮大小 |
| `disabled` | `boolean` | `false` | 是否禁用 |
| `loading` | `boolean` | `false` | 是否显示加载状态 |
| `onClick` | `(event: MouseEvent) => void` | - | 点击事件处理函数 |
| `children` | `ReactNode` | - | 按钮内容 |

#### 示例

##### 不同变体
```jsx
<Button variant="primary">主要按钮</Button>
<Button variant="secondary">次要按钮</Button>
<Button variant="danger">危险按钮</Button>
```

##### 不同大小
```jsx
<Button size="small">小按钮</Button>
<Button size="medium">中等按钮</Button>
<Button size="large">大按钮</Button>
```

##### 加载状态
```jsx
<Button loading={true}>加载中...</Button>
```

##### 禁用状态
```jsx
<Button disabled={true}>禁用按钮</Button>
```

### Input 组件

#### 基本用法
```jsx
import { Input } from './components/Input';

function Form() {
  const [value, setValue] = useState('');
  
  return (
    <Input
      value={value}
      onChange={(e) => setValue(e.target.value)}
      placeholder="请输入内容"
    />
  );
}
```

#### Props API

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `value` | `string` | - | 输入值 |
| `onChange` | `(event: ChangeEvent<HTMLInputElement>) => void` | - | 值变化回调 |
| `placeholder` | `string` | - | 占位符文本 |
| `type` | `'text' \| 'password' \| 'email' \| 'number'` | `'text'` | 输入类型 |
| `disabled` | `boolean` | `false` | 是否禁用 |
| `error` | `boolean` | `false` | 是否显示错误状态 |
| `errorMessage` | `string` | - | 错误提示信息 |

#### 示例

##### 不同类型的输入
```jsx
<Input type="text" placeholder="文本输入" />
<Input type="email" placeholder="邮箱输入" />
<Input type="password" placeholder="密码输入" />
<Input type="number" placeholder="数字输入" />
```

##### 错误状态
```jsx
<Input 
  error={true}
  errorMessage="请输入有效的邮箱地址"
  placeholder="邮箱"
/>
```

### Modal 组件

#### 基本用法
```jsx
import { Modal } from './components/Modal';

function App() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div>
      <Button onClick={() => setIsOpen(true)}>打开模态框</Button>
      <Modal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="确认操作"
      >
        <p>您确定要执行此操作吗？</p>
        <div>
          <Button onClick={() => setIsOpen(false)}>取消</Button>
          <Button variant="primary">确认</Button>
        </div>
      </Modal>
    </div>
  );
}
```

#### Props API

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `isOpen` | `boolean` | `false` | 是否显示模态框 |
| `onClose` | `() => void` | - | 关闭回调 |
| `title` | `string` | - | 模态框标题 |
| `children` | `ReactNode` | - | 模态框内容 |
| `size` | `'small' \| 'medium' \| 'large'` | `'medium'` | 模态框大小 |
| `closable` | `boolean` | `true` | 是否显示关闭按钮 |

## Vue 组件文档

### VButton 组件

#### 基本用法
```vue
<template>
  <div>
    <VButton>默认按钮</VButton>
    <VButton variant="primary">主要按钮</VButton>
    <VButton variant="secondary">次要按钮</VButton>
  </div>
</template>

<script>
import { VButton } from './components/VButton.vue';

export default {
  components: {
    VButton
  }
}
</script>
```

#### Props API

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `variant` | `String` | `'primary'` | 按钮样式变体 |
| `size` | `String` | `'medium'` | 按钮大小 |
| `disabled` | `Boolean` | `false` | 是否禁用 |
| `loading` | `Boolean` | `false` | 是否显示加载状态 |

#### 事件

| 事件名 | 描述 | 参数 |
|--------|------|------|
| `click` | 点击事件 | `event: MouseEvent` |

#### 示例

##### 不同变体
```vue
<VButton variant="primary">主要按钮</VButton>
<VButton variant="secondary">次要按钮</VButton>
<VButton variant="danger">危险按钮</VButton>
```

##### 事件处理
```vue
<template>
  <VButton @click="handleClick">点击我</VButton>
</template>

<script>
export default {
  methods: {
    handleClick(event) {
      console.log('按钮被点击了', event);
    }
  }
}
</script>
```

## Angular 组件文档

### NgButton 组件

#### 基本用法
```typescript
import { Component } from '@angular/core';
import { NgButtonComponent } from './components/ng-button.component';

@Component({
  selector: 'app-root',
  template: `
    <ng-button>默认按钮</ng-button>
    <ng-button variant="primary">主要按钮</ng-button>
    <ng-button variant="secondary">次要按钮</ng-button>
  `,
  imports: [NgButtonComponent]
})
export class AppComponent {}
```

#### 输入属性

| 属性 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `variant` | `'primary' \| 'secondary' \| 'danger'` | `'primary'` | 按钮样式变体 |
| `size` | `'small' \| 'medium' \| 'large'` | `'medium'` | 按钮大小 |
| `disabled` | `boolean` | `false` | 是否禁用 |
| `loading` | `boolean` | `false` | 是否显示加载状态 |

#### 输出事件

| 事件 | 类型 | 描述 |
|------|------|------|
| `buttonClick` | `EventEmitter<MouseEvent>` | 点击事件 |

#### 示例

##### 不同变体
```html
<ng-button variant="primary">主要按钮</ng-button>
<ng-button variant="secondary">次要按钮</ng-button>
<ng-button variant="danger">危险按钮</ng-button>
```

##### 事件处理
```html
<ng-button (buttonClick)="onButtonClick($event)">点击我</ng-button>
```

```typescript
export class AppComponent {
  onButtonClick(event: MouseEvent) {
    console.log('按钮被点击了', event);
  }
}
```

## 样式指南

### CSS 变量
```css
:root {
  --primary-color: #007bff;
  --secondary-color: #6c757d;
  --danger-color: #dc3545;
  --success-color: #28a745;
  --warning-color: #ffc107;
  --info-color: #17a2b8;
  
  --font-size-small: 0.875rem;
  --font-size-medium: 1rem;
  --font-size-large: 1.25rem;
  
  --spacing-small: 0.5rem;
  --spacing-medium: 1rem;
  --spacing-large: 1.5rem;
}
```

### 主题定制
```css
/* 深色主题 */
[data-theme="dark"] {
  --primary-color: #0d6efd;
  --background-color: #212529;
  --text-color: #ffffff;
}

/* 浅色主题 */
[data-theme="light"] {
  --primary-color: #007bff;
  --background-color: #ffffff;
  --text-color: #212529;
}
```

## 最佳实践

### 组件设计原则
1. **单一职责**: 每个组件只负责一个功能
2. **可复用性**: 组件应该可以在不同场景下复用
3. **可配置性**: 通过props/inputs提供配置选项
4. **可访问性**: 遵循WCAG指南，支持键盘导航和屏幕阅读器

### 性能优化
1. **懒加载**: 大型组件使用动态导入
2. **记忆化**: 使用React.memo、Vue的computed等
3. **虚拟滚动**: 长列表使用虚拟滚动
4. **代码分割**: 按路由分割代码

### 测试建议
1. **单元测试**: 测试组件的渲染和交互
2. **快照测试**: 确保UI不会意外改变
3. **集成测试**: 测试组件间的交互
4. **可访问性测试**: 使用axe-core等工具测试可访问性

## 贡献指南

### 开发环境设置
```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 运行测试
npm test

# 构建
npm run build
```

### 代码规范
- 使用ESLint和Prettier
- 遵循组件命名约定
- 编写完整的TypeScript类型定义
- 添加JSDoc注释

### 提交规范
```
feat: 新功能
fix: 修复bug
docs: 文档更新
style: 代码格式调整
refactor: 代码重构
test: 测试相关
chore: 构建过程或辅助工具的变动
```