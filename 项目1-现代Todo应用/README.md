# 项目1：现代Todo应用 - 用Cursor+AI快速开发

**基于GitHub项目：todomvc-app-template**

---

## 📋 项目概述

### 🎯 项目目标

通过分析GitHub上的经典Todo应用项目，学习如何用Cursor+AI快速开发一个现代化的任务管理应用。

### 🔧 技术栈

- **前端框架**：React 18 + TypeScript
- **样式方案**：Tailwind CSS + Headless UI
- **状态管理**：Zustand
- **数据存储**：LocalStorage + IndexedDB
- **构建工具**：Vite
- **代码质量**：ESLint + Prettier

### ✨ 功能特点

- ✅ 任务的增删改查
- ✅ 任务状态切换（完成/未完成）
- ✅ 任务过滤（全部/活跃/已完成）
- ✅ 任务搜索和排序
- ✅ 拖拽排序功能
- ✅ 数据持久化存储
- ✅ 响应式设计
- ✅ 键盘快捷键支持

---

## 🚀 快速开始

### 环境要求

- Node.js 18+
- npm 或 yarn
- Cursor编辑器

### 项目初始化

```bash
# 克隆项目模板
git clone https://github.com/tastejs/todomvc-app-template.git modern-todo-app
cd modern-todo-app

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

---

## 📚 教学大纲

### 第一部分：项目分析（10分钟）

1. **项目结构分析**
   - 目录结构解析
   - 配置文件说明
   - 依赖关系梳理

2. **技术选型分析**
   - 为什么选择React + TypeScript
   - Tailwind CSS的优势
   - 状态管理方案对比

3. **功能需求分析**
   - 核心功能拆解
   - 用户体验设计
   - 技术难点识别

### 第二部分：环境搭建（5分钟）

1. **Cursor配置**
   - 项目设置
   - 插件推荐
   - 快捷键配置

2. **开发环境**
   - Vite配置优化
   - TypeScript配置
   - ESLint规则设置

### 第三部分：核心功能开发（25分钟）

1. **项目结构搭建**
   - 组件架构设计
   - 路由配置
   - 样式系统建立

2. **状态管理实现**
   - Zustand store设计
   - 数据模型定义
   - 持久化策略

3. **核心组件开发**
   - TodoList组件
   - TodoItem组件
   - AddTodo组件
   - FilterBar组件

4. **功能实现**
   - 添加任务
   - 删除任务
   - 编辑任务
   - 状态切换
   - 过滤功能

### 第四部分：高级功能（10分钟）

1. **拖拽排序**
   - react-beautiful-dnd集成
   - 拖拽逻辑实现
   - 状态同步

2. **搜索功能**
   - 实时搜索实现
   - 搜索优化
   - 高亮显示

3. **数据持久化**
   - LocalStorage集成
   - IndexedDB升级
   - 数据迁移策略

### 第五部分：优化和部署（5分钟）

1. **性能优化**
   - 组件优化
   - 渲染优化
   - 打包优化

2. **部署配置**
   - 构建配置
   - 静态部署
   - CI/CD集成

---

## 🛠️ Cursor开发技巧

### 1. 项目初始化

**使用Cursor快速创建项目结构：**

```typescript
// 在Cursor中使用Cmd+K生成项目结构
// 提示词：创建一个React + TypeScript + Tailwind的Todo应用项目结构

src/
├── components/          // 组件目录
│   ├── TodoList.tsx    // 任务列表组件
│   ├── TodoItem.tsx    // 任务项组件
│   ├── AddTodo.tsx     // 添加任务组件
│   └── FilterBar.tsx   // 过滤栏组件
├── store/              // 状态管理
│   └── todoStore.ts    // Todo状态管理
├── types/              // 类型定义
│   └── todo.ts         // Todo类型
├── utils/              // 工具函数
│   └── storage.ts      // 存储工具
└── App.tsx             // 主应用组件
```

### 2. 组件生成

**使用Cursor快速生成React组件：**

```typescript
// 使用Cmd+K生成TodoItem组件
// 提示词：创建一个TodoItem组件，包含任务文本、完成状态、编辑功能、删除按钮

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  onEdit: (id: string, text: string) => void;
}

export const TodoItem: React.FC<TodoItemProps> = ({
  todo,
  onToggle,
  onDelete,
  onEdit
}) => {
  // Cursor会自动生成完整的组件实现
};
```

### 3. 状态管理

**使用Cursor快速生成Zustand store：**

```typescript
// 使用Cmd+K生成状态管理
// 提示词：创建Zustand store管理Todo状态，包含添加、删除、编辑、过滤功能

interface TodoStore {
  todos: Todo[];
  filter: 'all' | 'active' | 'completed';
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  deleteTodo: (id: string) => void;
  editTodo: (id: string, text: string) => void;
  setFilter: (filter: 'all' | 'active' | 'completed') => void;
  clearCompleted: () => void;
}
```

### 4. 样式优化

**使用Cursor快速生成Tailwind样式：**

```typescript
// 使用Cmd+K优化组件样式
// 提示词：为TodoItem组件添加现代化的Tailwind样式，包含hover效果、动画过渡、响应式设计

<div className="flex items-center justify-between p-4 bg-white border border-gray-200 rounded-lg shadow-sm hover:shadow-md transition-shadow duration-200">
  {/* Cursor会自动生成完整的样式代码 */}
</div>
```

---

## 📖 详细开发步骤

### 步骤1：项目初始化

1. **创建新项目**
   ```bash
   npm create vite@latest modern-todo-app -- --template react-ts
   cd modern-todo-app
   npm install
   ```

2. **安装依赖**
   ```bash
   npm install zustand tailwindcss @headlessui/react react-beautiful-dnd
   npm install -D @types/react-beautiful-dnd
   ```

3. **配置Tailwind CSS**
   ```bash
   npx tailwindcss init -p
   ```

### 步骤2：类型定义

```typescript
// src/types/todo.ts
export interface Todo {
  id: string;
  text: string;
  completed: boolean;
  createdAt: Date;
  updatedAt: Date;
}

export type Filter = 'all' | 'active' | 'completed';
```

### 步骤3：状态管理

```typescript
// src/store/todoStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { Todo, Filter } from '../types/todo';

interface TodoStore {
  todos: Todo[];
  filter: Filter;
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  deleteTodo: (id: string) => void;
  editTodo: (id: string, text: string) => void;
  setFilter: (filter: Filter) => void;
  clearCompleted: () => void;
}

export const useTodoStore = create<TodoStore>()(
  persist(
    (set, get) => ({
      todos: [],
      filter: 'all',
      
      addTodo: (text: string) => {
        const newTodo: Todo = {
          id: crypto.randomUUID(),
          text,
          completed: false,
          createdAt: new Date(),
          updatedAt: new Date(),
        };
        set((state) => ({
          todos: [...state.todos, newTodo],
        }));
      },
      
      toggleTodo: (id: string) => {
        set((state) => ({
          todos: state.todos.map((todo) =>
            todo.id === id
              ? { ...todo, completed: !todo.completed, updatedAt: new Date() }
              : todo
          ),
        }));
      },
      
      deleteTodo: (id: string) => {
        set((state) => ({
          todos: state.todos.filter((todo) => todo.id !== id),
        }));
      },
      
      editTodo: (id: string, text: string) => {
        set((state) => ({
          todos: state.todos.map((todo) =>
            todo.id === id
              ? { ...todo, text, updatedAt: new Date() }
              : todo
          ),
        }));
      },
      
      setFilter: (filter: Filter) => {
        set({ filter });
      },
      
      clearCompleted: () => {
        set((state) => ({
          todos: state.todos.filter((todo) => !todo.completed),
        }));
      },
    }),
    {
      name: 'todo-storage',
    }
  )
);
```

### 步骤4：核心组件开发

```typescript
// src/components/TodoItem.tsx
import React, { useState } from 'react';
import { Todo } from '../types/todo';

interface TodoItemProps {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  onEdit: (id: string, text: string) => void;
}

export const TodoItem: React.FC<TodoItemProps> = ({
  todo,
  onToggle,
  onDelete,
  onEdit,
}) => {
  const [isEditing, setIsEditing] = useState(false);
  const [editText, setEditText] = useState(todo.text);

  const handleEdit = () => {
    if (editText.trim()) {
      onEdit(todo.id, editText.trim());
      setIsEditing(false);
    }
  };

  const handleKeyPress = (e: React.KeyboardEvent) => {
    if (e.key === 'Enter') {
      handleEdit();
    } else if (e.key === 'Escape') {
      setEditText(todo.text);
      setIsEditing(false);
    }
  };

  return (
    <div className="flex items-center justify-between p-4 bg-white border border-gray-200 rounded-lg shadow-sm hover:shadow-md transition-shadow duration-200">
      <div className="flex items-center space-x-3">
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={() => onToggle(todo.id)}
          className="w-5 h-5 text-blue-600 border-gray-300 rounded focus:ring-blue-500"
        />
        
        {isEditing ? (
          <input
            type="text"
            value={editText}
            onChange={(e) => setEditText(e.target.value)}
            onBlur={handleEdit}
            onKeyDown={handleKeyPress}
            className="flex-1 px-3 py-1 border border-gray-300 rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
            autoFocus
          />
        ) : (
          <span
            className={`flex-1 cursor-pointer ${
              todo.completed
                ? 'line-through text-gray-500'
                : 'text-gray-900'
            }`}
            onDoubleClick={() => setIsEditing(true)}
          >
            {todo.text}
          </span>
        )}
      </div>
      
      <div className="flex items-center space-x-2">
        <button
          onClick={() => setIsEditing(true)}
          className="p-1 text-gray-400 hover:text-gray-600 transition-colors"
          title="编辑"
        >
          ✏️
        </button>
        <button
          onClick={() => onDelete(todo.id)}
          className="p-1 text-gray-400 hover:text-red-600 transition-colors"
          title="删除"
        >
          🗑️
        </button>
      </div>
    </div>
  );
};
```

### 步骤5：主应用组件

```typescript
// src/App.tsx
import React, { useState } from 'react';
import { useTodoStore } from './store/todoStore';
import { TodoItem } from './components/TodoItem';
import { Filter } from './types/todo';

function App() {
  const {
    todos,
    filter,
    addTodo,
    toggleTodo,
    deleteTodo,
    editTodo,
    setFilter,
    clearCompleted,
  } = useTodoStore();

  const [newTodoText, setNewTodoText] = useState('');

  const filteredTodos = todos.filter((todo) => {
    switch (filter) {
      case 'active':
        return !todo.completed;
      case 'completed':
        return todo.completed;
      default:
        return true;
    }
  });

  const activeTodosCount = todos.filter((todo) => !todo.completed).length;

  const handleAddTodo = (e: React.FormEvent) => {
    e.preventDefault();
    if (newTodoText.trim()) {
      addTodo(newTodoText.trim());
      setNewTodoText('');
    }
  };

  return (
    <div className="min-h-screen bg-gray-50 py-8">
      <div className="max-w-2xl mx-auto px-4">
        <h1 className="text-3xl font-bold text-center text-gray-900 mb-8">
          Todo应用
        </h1>
        
        {/* 添加任务 */}
        <form onSubmit={handleAddTodo} className="mb-6">
          <div className="flex space-x-3">
            <input
              type="text"
              value={newTodoText}
              onChange={(e) => setNewTodoText(e.target.value)}
              placeholder="添加新任务..."
              className="flex-1 px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
            <button
              type="submit"
              className="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 transition-colors"
            >
              添加
            </button>
          </div>
        </form>

        {/* 过滤栏 */}
        <div className="flex items-center justify-between mb-6">
          <div className="flex space-x-2">
            {(['all', 'active', 'completed'] as Filter[]).map((f) => (
              <button
                key={f}
                onClick={() => setFilter(f)}
                className={`px-4 py-2 rounded-lg transition-colors ${
                  filter === f
                    ? 'bg-blue-600 text-white'
                    : 'bg-white text-gray-700 hover:bg-gray-100'
                }`}
              >
                {f === 'all' ? '全部' : f === 'active' ? '活跃' : '已完成'}
              </button>
            ))}
          </div>
          
          {todos.some((todo) => todo.completed) && (
            <button
              onClick={clearCompleted}
              className="px-4 py-2 text-sm text-red-600 hover:text-red-800 transition-colors"
            >
              清除已完成
            </button>
          )}
        </div>

        {/* 任务列表 */}
        <div className="space-y-3">
          {filteredTodos.length === 0 ? (
            <div className="text-center py-8 text-gray-500">
              {filter === 'all' ? '暂无任务' : 
               filter === 'active' ? '暂无活跃任务' : '暂无已完成任务'}
            </div>
          ) : (
            filteredTodos.map((todo) => (
              <TodoItem
                key={todo.id}
                todo={todo}
                onToggle={toggleTodo}
                onDelete={deleteTodo}
                onEdit={editTodo}
              />
            ))
          )}
        </div>

        {/* 统计信息 */}
        <div className="mt-6 text-center text-sm text-gray-500">
          {activeTodosCount} 个活跃任务，{todos.length - activeTodosCount} 个已完成
        </div>
      </div>
    </div>
  );
}

export default App;
```

---

## 🎯 学习重点

### 1. Cursor开发技巧

- **组件快速生成**：使用Cmd+K快速生成React组件
- **类型定义**：利用TypeScript提升代码质量
- **样式优化**：使用Tailwind CSS快速构建UI
- **状态管理**：掌握Zustand轻量级状态管理

### 2. 现代React开发

- **函数组件**：使用React Hooks进行状态管理
- **性能优化**：合理使用useMemo和useCallback
- **组件设计**：单一职责原则和组件复用
- **类型安全**：TypeScript类型定义和检查

### 3. 用户体验优化

- **响应式设计**：适配不同屏幕尺寸
- **交互反馈**：hover效果和动画过渡
- **键盘支持**：快捷键和键盘导航
- **数据持久化**：本地存储和状态恢复

---

## 📝 练习题

### 基础练习

1. **添加任务优先级功能**
   - 为Todo添加优先级字段（高/中/低）
   - 在UI中显示优先级标识
   - 支持按优先级排序

2. **添加任务分类功能**
   - 为Todo添加分类字段
   - 实现分类过滤功能
   - 支持分类的颜色标识

3. **添加任务时间管理**
   - 为Todo添加截止时间
   - 显示剩余时间
   - 过期任务提醒

### 进阶练习

1. **添加拖拽排序功能**
   - 集成react-beautiful-dnd
   - 实现任务拖拽排序
   - 保持排序状态

2. **添加搜索功能**
   - 实现实时搜索
   - 支持模糊匹配
   - 高亮搜索结果

3. **添加数据导出功能**
   - 支持导出为JSON格式
   - 支持导出为CSV格式
   - 支持导入功能

### 高级练习

1. **添加协作功能**
   - 多用户支持
   - 实时同步
   - 冲突解决

2. **添加数据分析**
   - 任务完成统计
   - 时间分析报告
   - 效率趋势图

3. **添加移动端适配**
   - 响应式优化
   - 触摸手势支持
   - PWA功能

---

## 🚀 部署指南

### 静态部署

```bash
# 构建项目
npm run build

# 部署到Vercel
npx vercel --prod

# 部署到Netlify
npx netlify deploy --prod --dir=dist
```

### 环境变量配置

```bash
# .env.local
VITE_APP_TITLE=现代Todo应用
VITE_APP_VERSION=1.0.0
```

---

## 📚 参考资源

### 官方文档

- [React官方文档](https://react.dev/)
- [TypeScript官方文档](https://www.typescriptlang.org/)
- [Tailwind CSS文档](https://tailwindcss.com/)
- [Zustand文档](https://github.com/pmndrs/zustand)

### 学习资源

- [React最佳实践](https://react.dev/learn)
- [TypeScript入门教程](https://www.typescriptlang.org/docs/)
- [Tailwind CSS教程](https://tailwindcss.com/docs/utility-first)

### 相关项目

- [TodoMVC](https://todomvc.com/)
- [React Todo App](https://github.com/facebook/react/tree/main/packages/react-dom/src/__tests__)
- [Modern Todo App](https://github.com/tastejs/todomvc-app-template)

---

**开始学习，掌握现代Todo应用开发！** 🚀
