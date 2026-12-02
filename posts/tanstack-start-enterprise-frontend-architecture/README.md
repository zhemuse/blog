# TanStack Start 企业级前端架构与目录设计

基于 **TanStack Start + React 19 + TypeScript + shadcn/ui + Zustand + TanStack Query + Axios**，采用：

**Feature-Based Architecture（业务模块化架构）+ Lightweight Layered Architecture（轻量分层架构）。**

整体架构以业务模块为核心，强调高内聚、低耦合、职责明确、按需抽象，适用于中大型企业管理平台、数据管理平台以及多人协作开发。

本方案在原有架构设计基础上，进一步精简目录层级，明确 Axios 数据请求方案，避免不必要的架构设计。

## 一、技术栈选型

| 技术                | 定位      | 核心职责                        |
| ----------------- | ------- | --------------------------- |
| TanStack Start    | 应用框架    | 应用生命周期、SSR、Server Functions |
| TanStack Router   | 路由管理    | 文件路由、路由守卫、类型安全导航            |
| React 19          | UI 框架   | 组件化、视图渲染                    |
| TypeScript        | 类型系统    | 类型安全、接口约束                   |
| Vite              | 构建工具    | 开发服务器、构建、热更新                |
| shadcn/ui         | UI 组件体系 | 基础组件、设计系统                   |
| Tailwind CSS      | 样式系统    | 原子化 CSS、主题管理                |
| Zustand           | 客户端状态   | 全局交互状态、用户偏好                 |
| TanStack Query    | 服务端状态   | 数据缓存、请求管理、轮询、数据同步           |
| **Axios**         | HTTP 请求 | 接口请求、拦截器、超时、请求取消            |
| Zod               | 数据校验    | 表单、路由参数、接口数据校验              |
| React Hook Form   | 表单管理    | 表单状态、复杂表单校验                 |
| TanStack Table    | 表格管理    | 分页、排序、筛选                    |
| OpenAPI           | 接口契约    | 前后端接口定义、类型生成                |
| Vitest            | 单元测试    | 组件、函数及业务逻辑测试                |
| Playwright        | E2E 测试  | 端到端业务流程测试                   |
| MSW               | 接口 Mock | 模拟后端 API                    |
| pnpm              | 包管理     | 依赖管理、工作空间                   |
| ESLint + Prettier | 工程规范    | 代码检查、代码格式化                  |

其中 Zod、React Hook Form、TanStack Table、OpenAPI 和测试工具属于推荐配套选型，根据项目实际需要引入。

## 二、整体架构

### 2.1 系统架构

```text
浏览器 → TanStack Start 管理后台
            └─ 业务模块 → TanStack Query → Axios → 同源 /api → Django REST API
```

### 2.2 架构核心原则

- **路由与业务分离**：`routes` 负责路由组织，不承载复杂业务逻辑。
- **业务模块化**：`features` 负责独立业务领域，业务相关代码就近管理。
- **组件分层**：基础组件、公共组件、业务组件、页面组件各自独立。
- **状态分离**：TanStack Query 管理服务端数据，Zustand 管理客户端状态。
- **统一请求层**：Axios 负责所有常规 REST API 请求。
- **前后端分离**：TanStack Start 负责前端应用，Django 负责后端业务。
- **按需抽象**：不提前创建无实际用途的目录、类和中间层。

## 三、完整项目目录结构

### 3.1 项目整体目录

推荐采用单应用仓库，现阶段不引入 Monorepo，也不引入复杂的 DDD 或 Clean Architecture。

```text
admin-frontend/
├── public/                          # 公共静态资源
│   ├── images/
│   ├── icons/
│   ├── fonts/
│   └── favicon.ico
│
├── src/
│   ├── routes/                      # TanStack 文件路由
│   │   ├── __root.tsx                # 根路由、全局上下文
│   │   ├── index.tsx                 # 首页入口
│   │   ├── _auth/
│   │   │   ├── route.tsx             # 认证布局
│   │   │   └── login.tsx
│   │   └── _app/
│   │       ├── route.tsx             # 主布局、登录校验
│   │       ├── dashboard.tsx
│   │       ├── tasks/
│   │       │   ├── index.tsx
│   │       │   ├── create.tsx
│   │       │   └── $taskId.tsx
│   │       ├── simulation/
│   │       │   └── index.tsx
│   │       ├── collection/
│   │       │   └── index.tsx
│   │       ├── datasets/
│   │       │   ├── index.tsx
│   │       │   └── $datasetId.tsx
│   │       ├── resources/
│   │       │   └── index.tsx
│   │       ├── devices/
│   │       │   └── index.tsx
│   │       ├── logs/
│   │       │   └── index.tsx
│   │       ├── quality/
│   │       │   └── index.tsx
│   │       └── settings/
│   │           ├── index.tsx
│   │           ├── users.tsx
│   │           └── roles.tsx
│   │
│   ├── features/                    # 业务模块
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── tasks/
│   │   ├── simulation/
│   │   ├── collection/
│   │   ├── datasets/
│   │   ├── resources/
│   │   ├── devices/
│   │   ├── logs/
│   │   ├── quality/
│   │   └── settings/
│   │
│   ├── components/                  # 公共组件
│   │   ├── ui/                      # shadcn/ui 基础组件
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── table.tsx
│   │   │   ├── select.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── card.tsx
│   │   │   ├── sidebar.tsx
│   │   │   └── skeleton.tsx
│   │   ├── common/                  # 通用组合组件
│   │   │   ├── data-table/
│   │   │   ├── page-header.tsx
│   │   │   ├── search-input.tsx
│   │   │   ├── status-badge.tsx
│   │   │   ├── confirm-dialog.tsx
│   │   │   ├── empty-state.tsx
│   │   │   ├── loading-state.tsx
│   │   │   └── error-state.tsx
│   │   └── layouts/                 # 公共布局组件
│   │       ├── app-layout.tsx
│   │       ├── auth-layout.tsx
│   │       ├── app-sidebar.tsx
│   │       ├── app-header.tsx
│   │       ├── page-container.tsx
│   │       └── navigation.ts
│   │
│   ├── hooks/                       # 公共 Hooks
│   │   ├── use-mobile.ts
│   │   ├── use-debounce.ts
│   │   ├── use-disclosure.ts
│   │   └── use-local-storage.ts
│   │
│   ├── stores/                      # Zustand 全局状态
│   │   ├── app.store.ts
│   │   └── preferences.store.ts
│   │
│   ├── lib/                         # 公共基础设施
│   │   ├── http.ts                  # Axios 请求封装
│   │   ├── query-client.ts          # QueryClient 配置
│   │   ├── error.ts                 # 统一错误处理
│   │   ├── env.ts                   # 环境变量
│   │   ├── types.ts                 # 公共类型
│   │   ├── utils.ts                 # 公共工具函数
│   │   └── format.ts                # 通用格式化
│   │
│   ├── styles/                      # 全局样式
│   │   ├── globals.css
│   │   └── theme.css
│   │
│   ├── router.tsx                   # Router 初始化
│   └── routeTree.gen.ts             # 自动生成的路由树
│
├── tests/
│   ├── e2e/                         # E2E 测试
│   ├── integration/                 # 集成测试
│   ├── mocks/                       # MSW Mock
│   └── setup.ts
│
├── docs/
│   ├── architecture.md
│   └── development.md
│
├── scripts/                         # 工程辅助脚本
├── .github/workflows/               # CI/CD
├── .env.example
├── .gitignore
├── .prettierrc
├── .prettierignore
├── eslint.config.js
├── components.json                  # shadcn/ui 配置
├── vite.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── tsconfig.json
├── package.json
├── pnpm-lock.yaml
├── Dockerfile
└── README.md
```

上述业务目录是以机器人数据平台为例进行的规划，实际开发时按照业务需求逐步创建，不需要一次性建立所有空目录。

### 3.2 核心目录职责

| 目录                | 职责                          |
| ----------------- | --------------------------- |
| `public/`         | 图片、字体、图标等公共静态资源             |
| `src/routes/`     | 路由组织、页面入口、权限守卫              |
| `src/features/`   | 业务页面、业务组件、接口、业务状态           |
| `src/components/` | 基础组件、公共组件、布局组件              |
| `src/hooks/`      | 跨业务复用的 React Hooks          |
| `src/stores/`     | Zustand 全局客户端状态             |
| `src/lib/`        | HTTP 请求、QueryClient、公共工具及类型 |
| `src/styles/`     | 全局样式、Tailwind CSS、主题        |
| `tests/`          | 自动化测试                       |
| `docs/`           | 项目及架构文档                     |

### 3.3 目录精简说明

| 原目录          | 调整方案                                 |
| ------------ | ------------------------------------ |
| `assets/`    | 删除，当前静态资源统一使用 `public/`              |
| `config/`    | 删除，配置跟随所属模块                          |
| `utils/`     | 合并到 `lib/utils.ts`、`lib/format.ts`   |
| `types/`     | 公共类型放入 `lib/types.ts`，业务类型放入 Feature |
| `providers/` | 全局 Provider 在根路由或 Router 中初始化        |
| `server/`    | 暂不创建，后续有 SSR 服务端请求或 BFF 需求时增加        |

例如，导航配置放在 `components/layouts/navigation.ts`，环境变量放在 `lib/env.ts`，没有必要建立统一的 `config/` 目录。

**最终 **`src/`** 下只保留七个核心目录。**

## 四、核心业务模块设计（Features）

`features` 是整个项目最核心的目录，采用业务聚合的方式管理代码。

一个完整的业务模块应该拥有自己的：

- 页面和业务组件
- API 请求
- Query Keys、Queries 和 Mutations
- 业务类型及数据校验
- 业务 Hooks 和客户端状态（按需）

### 4.1 业务模块目录结构

以任务管理模块为例：

```text
features/
└── tasks/
    ├── components/                  # 业务组件
    │   ├── task-table.tsx
    │   ├── task-columns.tsx
    │   ├── task-filter.tsx
    │   ├── task-form.tsx
    │   ├── task-status.tsx
    │   ├── task-detail.tsx
    │   └── task-create-dialog.tsx
    │
    ├── pages/                       # 页面级组件
    │   ├── task-list-page.tsx
    │   ├── task-create-page.tsx
    │   └── task-detail-page.tsx
    │
    ├── api.ts                       # Axios 接口请求
    ├── queries.ts                   # Query Keys、Queries
    ├── mutations.ts                 # 创建、修改、删除
    ├── types.ts                     # 业务类型
    ├── schemas.ts                   # Zod 校验
    ├── hooks.ts                     # 业务 Hooks（可选）
    ├── store.ts                     # Zustand 业务状态（可选）
    ├── constants.ts                 # 业务常量（可选）
    ├── utils.ts                     # 业务工具函数（可选）
    └── index.ts                     # 模块公共导出
```

### 4.2 模块内部职责

| 文件或目录          | 职责                   |
| -------------- | -------------------- |
| `components/`  | 当前业务模块的专属组件          |
| `pages/`       | 页面级业务逻辑及组件组合         |
| `api.ts`       | 定义后端 API 请求          |
| `queries.ts`   | Query Keys、查询配置、缓存策略 |
| `mutations.ts` | 数据创建、更新、删除操作         |
| `types.ts`     | 当前业务模块类型             |
| `schemas.ts`   | Zod 表单和数据校验          |
| `hooks.ts`     | 可复用业务逻辑              |
| `store.ts`     | 模块内部共享的客户端状态         |
| `constants.ts` | 业务常量、状态映射            |
| `utils.ts`     | 当前模块的工具函数            |
| `index.ts`     | 对外暴露模块公共能力           |

### 4.3 按需扩展

对于简单业务，不需要完整的目录结构。

```text
features/
└── devices/
    ├── components/
    ├── pages/
    ├── api.ts
    ├── queries.ts
    ├── types.ts
    └── index.ts
```

当单个文件职责变多、代码量增长时，再将文件拆分为目录。

例如：

```text
queries.ts

# 业务复杂后演进为

queries/
├── keys.ts
├── list.ts
├── detail.ts
└── index.ts
```

不要在项目初期为每一种代码类型都创建独立目录。

### 4.4 模块依赖关系

上层依赖下层，避免反向依赖与循环依赖

正确的依赖方式：

```ts
// Feature 使用公共组件和请求层
import { Button } from '@/components/ui/button'
import { http } from '@/lib/http'
```

```ts
// 路由使用业务模块公共导出
import { TaskListPage } from '@/features/tasks'
```

不推荐的依赖方式：

```ts
// 公共组件依赖具体业务
import { TaskStatus } from '@/features/tasks/components/task-status'

// 跨业务直接引用内部实现
import { taskKeys } from '@/features/tasks/queries'
```

不同 Feature 之间原则上保持独立，确实需要跨模块访问时，通过模块的 `index.ts` 暴露公共能力。

## 五、TanStack Start 路由设计

采用 **File-Based Routing（文件路由）+ Pathless Layout（无路径布局路由）**。

TanStack Start 基于 TanStack Router，不需要额外引入 React Router。

### 5.1 路由结构

```text
routes/
├── __root.tsx
├── index.tsx
├── _auth/
│   ├── route.tsx
│   └── login.tsx
└── _app/
    ├── route.tsx
    ├── dashboard.tsx
    └── tasks/
        ├── index.tsx
        ├── create.tsx
        └── $taskId.tsx
```

实际访问路径：

| 路由文件                     | URL             |
| ------------------------ | --------------- |
| `index.tsx`              | `/`             |
| `_auth/login.tsx`        | `/login`        |
| `_app/dashboard.tsx`     | `/dashboard`    |
| `_app/tasks/index.tsx`   | `/tasks`        |
| `_app/tasks/create.tsx`  | `/tasks/create` |
| `_app/tasks/$taskId.tsx` | `/tasks/123`    |

其中：

- `__root.tsx`：应用根路由。
- `index.tsx`：当前路径的默认页面。
- `_auth`、`_app`：无路径布局，不出现在 URL 中。
- `route.tsx`：目录对应的路由及布局定义。
- `$taskId`：动态路由参数。
- `routeTree.gen.ts`：由 TanStack Router 自动生成，不手动维护。

### 5.2 应用布局

**Auth Layout**

登录、认证、账号相关页面

**App Layout**

侧边栏、顶部导航、业务工作区

### 5.3 路由层保持轻量

```tsx
// src/routes/_app/tasks/index.tsx

import { createFileRoute } from '@tanstack/react-router'
import { TaskListPage } from '@/features/tasks'

export const Route = createFileRoute('/_app/tasks/')({
  component: TaskListPage,
})
```

路由层主要负责：

| 能力                  | 职责         |
| ------------------- | ---------- |
| `component`         | 页面组件入口     |
| `beforeLoad`        | 登录校验、权限守卫  |
| `loader`            | 路由数据预加载    |
| `validateSearch`    | URL 查询参数校验 |
| `pendingComponent`  | 路由加载状态     |
| `errorComponent`    | 路由异常处理     |
| `notFoundComponent` | 404 页面     |

### 5.4 SSR 策略

如果管理后台由独立的 Django 服务提供 API，而且业务页面没有 SEO 需求，可以先采用客户端渲染，再按路由启用 SSR。

```tsx
// src/routes/_app/route.tsx

import { createFileRoute } from '@tanstack/react-router'
import { AppLayout } from '@/components/layouts/app-layout'

export const Route = createFileRoute('/_app')({
  ssr: false,
  component: AppLayout,
})
```

`AppLayout` 内部通过 `Outlet` 渲染子路由。

设置 `ssr: false` 后，该路由及其子路由不会在服务端执行页面渲染和对应的数据 Loader。登录布局 `_auth` 也可以采用相同配置。

这样可以简化浏览器认证、Axios 请求、Zustand 持久化等场景，同时不限制后续引入 SSR 或 Server Functions。

## 六、状态管理设计

状态管理按照数据来源、使用范围和生命周期进行分类，而不是将所有状态集中到 Zustand。

### 6.1 状态分类

| 用什么 | 管什么 |
| --- | --- |
| **TanStack Query** | **服务端状态**：任务、设备、用户信息、运行结果和统计数据。 |
| **Zustand** | **全局客户端状态**：侧边栏、主题和跨组件共享的界面偏好。 |
| **TanStack Router** | **URL 状态**：分页、搜索、筛选、排序和可分享的标签页。 |
| **React `useState`** | **局部状态**：弹窗开关、悬停和临时输入。 |
| **React Hook Form** | **表单状态**：字段值、校验结果和提交状态。 |

### 6.2 Zustand 设计

区分全局客户端状态和业务模块客户端状态。

```text
src/
├── stores/
│   ├── app.store.ts
│   └── preferences.store.ts
│
└── features/
    └── tasks/
        └── store.ts
```

全局状态示例：

```ts
// src/stores/app.store.ts

import { create } from 'zustand'

interface AppState {
  sidebarCollapsed: boolean

  setSidebarCollapsed: (value: boolean) => void
  toggleSidebar: () => void
}

export const useAppStore = create<AppState>((set) => ({
  sidebarCollapsed: false,

  setSidebarCollapsed: (value) =>
    set({ sidebarCollapsed: value }),

  toggleSidebar: () =>
    set((state) => ({
      sidebarCollapsed: !state.sidebarCollapsed,
    })),
}))
```

组件通过 Selector 获取需要的状态：

```ts
const sidebarCollapsed = useAppStore(
  (state) => state.sidebarCollapsed
)

const toggleSidebar = useAppStore(
  (state) => state.toggleSidebar
)
```

对于需要长期保存的界面偏好，可以使用 Zustand 的 `persist` 中间件。

Zustand 不应该存储：

- 后端返回的任务列表、设备列表等接口数据。
- 已经由 TanStack Query 管理的用户信息。
- 可以通过 URL 表达的分页和筛选状态。
- 仅在单个组件内使用的临时状态。
- 敏感认证凭证。

如果未来开启 SSR 并使用请求级 Zustand 状态，需要通过 Store Factory 和 Context 实现实例隔离。

### 6.3 TanStack Query 设计

每个业务模块维护自己的查询配置。

```text
features/
└── tasks/
    ├── api.ts
    ├── queries.ts
    ├── mutations.ts
    └── types.ts
```

Query Keys 与 Queries 在业务规模较小时统一放在 `queries.ts` 中。

```ts
// features/tasks/queries.ts

import { queryOptions } from '@tanstack/react-query'
import { listTasks, getTask } from './api'
import type { TaskFilters } from './types'

export const taskKeys = {
  all: ['tasks'] as const,

  lists: () =>
    [...taskKeys.all, 'list'] as const,

  list: (filters: TaskFilters) =>
    [...taskKeys.lists(), filters] as const,

  details: () =>
    [...taskKeys.all, 'detail'] as const,

  detail: (id: string) =>
    [...taskKeys.details(), id] as const,
}

export const taskQueries = {
  list: (filters: TaskFilters) =>
    queryOptions({
      queryKey: taskKeys.list(filters),
      queryFn: ({ signal }) => listTasks(filters, signal),
      staleTime: 30_000,
    }),

  detail: (id: string) =>
    queryOptions({
      queryKey: taskKeys.detail(id),
      queryFn: ({ signal }) => getTask(id, signal),
      staleTime: 10_000,
    }),
}
```

页面组件使用：

```ts
const { data, isPending, error } = useQuery(
  taskQueries.list(filters)
)
```

TanStack Query 自动管理缓存、请求取消、加载状态及数据更新。

### 6.4 Mutations 设计

```ts
// features/tasks/mutations.ts

import {
  useMutation,
  useQueryClient,
} from '@tanstack/react-query'

import { createTask } from './api'
import { taskKeys } from './queries'

export function useCreateTask() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: createTask,

    onSuccess: () =>
      queryClient.invalidateQueries({
        queryKey: taskKeys.lists(),
      }),
  })
}
```

创建任务后，通过 `invalidateQueries` 使相关缓存失效，活跃的任务列表查询自动重新获取数据。

不需要通过 Zustand 或 `useEffect` 手动同步任务数据。

### 6.5 数据更新流程

提交表单 → `useMutation` 调用业务 API → Axios 发送请求 → Django 写入 → 更新相关 Query 缓存 → 页面重新渲染。

### 6.6 实时数据管理

对于 GPU 节点、仿真任务、机器人设备等运行状态，可以通过 TanStack Query 实现轮询。

```ts
const { data } = useQuery({
  ...taskQueries.detail(taskId),

  refetchInterval: (query) => {
    const status = query.state.data?.status

    return status === 'running' ||
      status === 'pending'
      ? 5_000
      : false
  },
})
```

不同数据采用不同的刷新策略：

| 数据类型     | 推荐更新策略          |
| -------- | --------------- |
| 用户信息     | 登录时加载、按需刷新      |
| 任务列表     | 缓存 + 操作后刷新      |
| 运行中任务    | 3～5 秒轮询作为初始配置   |
| GPU 节点状态 | 5～10 秒轮询作为初始配置  |
| 设备在线状态   | 轮询或 WebSocket   |
| 实时日志     | SSE 或 WebSocket |
| 历史数据     | 按需加载、分页缓存       |
| 系统配置     | 长时间缓存、修改后刷新     |

轮询周期需要根据接口负载、在线用户数量和实时性要求调整。对于高频 GPU 指标、实时日志和设备遥测数据，后续可以采用 SSE 或 WebSocket，避免高频 REST API 请求。

## 七、TanStack Router 与 TanStack Query 集成

TanStack Router 负责路由生命周期和数据预加载，TanStack Query 负责数据缓存与数据生命周期。

两者共用同一个 QueryClient。

### 7.1 QueryClient 工厂

```ts
// src/lib/query-client.ts

import { QueryClient } from '@tanstack/react-query'

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        gcTime: 5 * 60 * 1000,
        retry: 1,
        refetchOnWindowFocus: true,
        refetchOnReconnect: true,
      },

      mutations: {
        retry: 0,
      },
    },
  })
}
```

| 配置项                    | 职责            |
| ---------------------- | ------------- |
| `staleTime`            | 数据保持新鲜的时间     |
| `gcTime`               | 非活跃缓存的垃圾回收时间  |
| `retry`                | 失败重试次数        |
| `refetchOnWindowFocus` | 窗口重新聚焦时刷新过期查询 |
| `refetchOnReconnect`   | 网络恢复时刷新过期查询   |

上述为项目默认策略，各业务模块可以覆盖。

对于 400、401、403、404 等通常不适合重试的错误，生产环境建议进一步通过统一错误类型控制重试策略。

### 7.2 Router 初始化

```tsx
// src/router.tsx

import { createRouter } from '@tanstack/react-router'
import {
  setupRouterSsrQueryIntegration,
} from '@tanstack/react-router-ssr-query'

import { routeTree } from './routeTree.gen'
import { createQueryClient } from '@/lib/query-client'

export function getRouter() {
  const queryClient = createQueryClient()

  const router = createRouter({
    routeTree,

    context: {
      queryClient,
    },

    defaultPreload: 'intent',
    defaultPreloadStaleTime: 0,
    scrollRestoration: true,
  })

  setupRouterSsrQueryIntegration({
    router,
    queryClient,
  })

  return router
}

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof getRouter>
  }
}
```

通过官方 SSR Query Integration 统一管理 QueryClientProvider、SSR 数据序列化以及客户端缓存恢复。

即使当前业务页面主要采用客户端渲染，也可以保留该集成，为后续 SSR 扩展提供基础。

QueryClient 在 `getRouter()` 内创建，避免 SSR 环境下不同请求共享同一个服务端缓存。

### 7.3 根路由

```tsx
// src/routes/__root.tsx

import type { ReactNode } from 'react'
import type { QueryClient } from '@tanstack/react-query'

import {
  HeadContent,
  Outlet,
  Scripts,
  createRootRouteWithContext,
} from '@tanstack/react-router'

import { Toaster } from '@/components/ui/sonner'
import '@/styles/globals.css'

interface RouterContext {
  queryClient: QueryClient
}

export const Route =
  createRootRouteWithContext<RouterContext>()({
    component: RootComponent,
    shellComponent: RootDocument,
  })

function RootComponent() {
  return (
    <>
      <Outlet />
      <Toaster />
    </>
  )
}

function RootDocument({
  children,
}: {
  children: ReactNode
}) {
  return (
    <html lang="zh-CN">
      <head>
        <HeadContent />
      </head>

      <body>
        {children}
        <Scripts />
      </body>
    </html>
  )
}
```

全局 Provider、全局消息通知、全局样式以及全局异常处理可以在 Router 和根路由中组织，不单独创建 `providers/` 目录。

### 7.4 路由数据预加载

此示例的 `queryClient.query()` 需要 TanStack Query v5.102 或更新版本。

```tsx
// src/routes/_app/tasks/$taskId.tsx

import { createFileRoute } from '@tanstack/react-router'

import {
  taskQueries,
  TaskDetailPage,
} from '@/features/tasks'

export const Route = createFileRoute(
  '/_app/tasks/$taskId'
)({
  loader: ({ context, params }) =>
    context.queryClient.query(
      taskQueries.detail(params.taskId)
    ),

  component: TaskDetailRoute,
})

function TaskDetailRoute() {
  const { taskId } = Route.useParams()

  return <TaskDetailPage taskId={taskId} />
}
```

页面通过相同的查询配置获取数据：

```tsx
// features/tasks/pages/task-detail-page.tsx

import { useSuspenseQuery } from '@tanstack/react-query'
import { taskQueries } from '../queries'

export function TaskDetailPage({
  taskId,
}: {
  taskId: string
}) {
  const { data: task } = useSuspenseQuery(
    taskQueries.detail(taskId)
  )

  return <div>{task.name}</div>
}
```

这样既能使用路由预加载，也能复用 TanStack Query 的缓存，减少不必要的重复请求。

## 八、shadcn/ui 组件体系设计

### 8.1 组件分层

采用四级组件体系。

| 层级 | 职责和示例 |
| --- | --- |
| **L4 · 页面组合** | `features/tasks/pages/`：TaskListPage、TaskDetailPage。 |
| **L3 · 业务组件** | `features/tasks/components/`：TaskTable、TaskForm、TaskStatus。 |
| **L2 · 公共组合组件** | `components/common/`：DataTable、ConfirmDialog、PageHeader。 |
| **L1 · 基础组件** | `components/ui/`：Button、Input、Dialog、Select。 |

### 8.2 基础组件层

```text
components/ui/
├── button.tsx
├── input.tsx
├── dialog.tsx
├── sheet.tsx
├── table.tsx
├── select.tsx
├── checkbox.tsx
├── dropdown-menu.tsx
├── badge.tsx
├── card.tsx
├── tooltip.tsx
├── skeleton.tsx
├── sidebar.tsx
└── sonner.tsx
```

由 shadcn/ui 提供基础组件源码，并根据项目设计规范进行定制。

基础组件只负责 UI 表现、交互和可访问性，不包含具体业务逻辑，不直接调用业务 API。

### 8.3 公共组件层

```text
components/common/
├── data-table/
│   ├── data-table.tsx
│   ├── data-table-pagination.tsx
│   ├── data-table-toolbar.tsx
│   └── index.ts
├── page-header.tsx
├── search-input.tsx
├── status-badge.tsx
├── confirm-dialog.tsx
├── empty-state.tsx
├── loading-state.tsx
└── error-state.tsx
```

公共组件通过组合基础组件实现跨业务复用。

例如 `DataTable` 统一提供分页、排序、筛选、多选及空状态能力，但不直接关心任务、设备或者数据集等具体业务。

### 8.4 业务组件层

```text
features/tasks/components/
├── task-table.tsx
├── task-columns.tsx
├── task-filter.tsx
├── task-form.tsx
└── task-status.tsx
```

业务组件可以理解业务数据结构、状态及交互逻辑，可以使用业务 Queries、Mutations 和 Store。

### 8.5 页面组件层

```text
features/tasks/pages/
├── task-list-page.tsx
├── task-create-page.tsx
└── task-detail-page.tsx
```

页面组件负责组织业务组件、页面布局和页面级交互逻辑。

### 8.6 主题及样式体系

```text
styles/
├── globals.css
└── theme.css
```

采用 Tailwind CSS + CSS Variables 管理统一的 Design Tokens。

**Design Tokens**

Primary

\#171717

Background

\#ffffff

Muted

\#f4f4f5

Success

\#16a34a

Warning

\#eab308

Destructive

\#dc2626

Primary

Secondary

Running

Failed

示例主题：中性色为主，业务状态使用语义化颜色

```css
/* styles/theme.css */

:root {
  --radius: 0.5rem;

  --background: #ffffff;
  --foreground: #171717;

  --primary: #171717;
  --primary-foreground: #ffffff;

  --muted: #f4f4f5;

  --success: #16a34a;
  --warning: #eab308;
  --destructive: #dc2626;
}

.dark {
  --background: #171717;
  --foreground: #fafafa;

  --primary: #fafafa;
  --primary-foreground: #171717;

  --muted: #262626;
}
```

```css
/* styles/globals.css */

@import "tailwindcss";
@import "./theme.css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);

  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);

  --color-muted: var(--muted);
  --color-success: var(--success);
  --color-warning: var(--warning);
  --color-destructive: var(--destructive);
}
```

这里以 Tailwind CSS v4 写法为例，实际初始化时需要保留 shadcn/ui 生成的完整主题变量。

统一管理颜色、圆角、字体、间距、阴影以及业务状态色，避免在业务组件中大量使用硬编码样式值。

## 九、API 请求层设计

采用 **Axios + TanStack Query + Django REST API** 的请求架构。

### 9.1 请求分层

各层职责：

| 层级               | 职责              |
| ---------------- | --------------- |
| React Components | 使用查询数据、触发业务操作   |
| TanStack Query   | 请求生命周期、缓存、数据同步  |
| Feature API      | 业务接口路径、参数及返回类型  |
| Axios            | HTTP 请求及统一请求配置  |
| Reverse Proxy    | API 转发、同源访问     |
| Django           | 后端业务逻辑、权限及数据持久化 |

TanStack Query 不直接承担 HTTP 请求实现，Axios 也不承担业务数据缓存，两者职责相互独立。

### 9.2 Axios 请求封装

```ts
// src/lib/http.ts

import axios from 'axios'
import { normalizeApiError } from './error'

export const http = axios.create({
  baseURL: '/api/v1',
  timeout: 30_000,
  withCredentials: true,

  headers: {
    Accept: 'application/json',
  },
})

http.interceptors.response.use(
  (response) => response,

  (error) => {
    if (axios.isCancel(error)) {
      return Promise.reject(error)
    }

    return Promise.reject(
      normalizeApiError(error)
    )
  },
)
```

统一管理：

- API Base URL。
- 请求超时。
- 请求取消。
- 认证信息。
- 请求及响应拦截器。
- HTTP 错误处理。

如果采用 Django Session 认证，需要额外配置 CSRF Token 获取和请求头，例如 Django 默认的 `csrftoken` Cookie 与 `X-CSRFToken` 请求头。

### 9.3 统一错误处理

```ts
// src/lib/error.ts

import axios from 'axios'

export class ApiError extends Error {
  constructor(
    message: string,
    public readonly status: number,
    public readonly details?: unknown,
  ) {
    super(message)
    this.name = 'ApiError'
  }
}

export function normalizeApiError(
  error: unknown,
): ApiError {
  if (axios.isAxiosError(error)) {
    const data = error.response?.data

    const message =
      typeof data?.detail === 'string'
        ? data.detail
        : error.message || '请求失败'

    return new ApiError(
      message,
      error.response?.status ?? 0,
      data,
    )
  }

  return new ApiError(
    error instanceof Error
      ? error.message
      : '未知错误',
    0,
  )
}
```

错误处理策略：

| 状态              | 处理方式                |
| --------------- | ------------------- |
| 400             | 参数错误、业务校验错误         |
| 401             | 未认证、登录状态失效          |
| 403             | 无操作权限               |
| 404             | 资源不存在               |
| 409             | 数据冲突                |
| 429             | 请求频率限制              |
| 500 / 502 / 503 | 服务异常                |
| 0               | 网络异常或其他无 HTTP 响应的错误 |

Axios 层统一处理错误格式，具体的 Toast、表单错误提示、页面异常展示交给应用层和业务层处理，避免重复弹出错误提示。

### 9.4 公共类型定义

```ts
// src/lib/types.ts

export interface PaginatedResponse<T> {
  count: number
  next: string | null
  previous: string | null
  results: T[]
}
```

业务类型跟随所属 Feature：

```ts
// features/tasks/types.ts

export type TaskStatus =
  | 'pending'
  | 'running'
  | 'completed'
  | 'failed'
  | 'cancelled'

export interface Task {
  id: string
  name: string
  status: TaskStatus
  createdAt: string
}

export interface TaskFilters {
  page: number
  pageSize: number
  search?: string
  status?: TaskStatus
}

export interface CreateTaskInput {
  name: string
}
```

上述分页结构参考 Django REST Framework 常见分页格式。实际字段名称、ID 类型及请求参数应以后端 OpenAPI 定义为准。

### 9.5 业务 API 定义

```ts
// features/tasks/api.ts

import { http } from '@/lib/http'
import type { PaginatedResponse } from '@/lib/types'

import type {
  Task,
  TaskFilters,
  CreateTaskInput,
} from './types'

export async function listTasks(
  filters: TaskFilters,
  signal?: AbortSignal,
) {
  const { pageSize, ...rest } = filters

  const { data } = await http.get<
    PaginatedResponse<Task>
  >('/tasks/', {
    params: {
      ...rest,
      page_size: pageSize,
    },
    signal,
  })

  return data
}

export async function getTask(
  id: string,
  signal?: AbortSignal,
) {
  const { data } = await http.get<Task>(
    `/tasks/${id}/`,
    { signal },
  )

  return data
}

export async function createTask(
  input: CreateTaskInput,
) {
  const { data } = await http.post<Task>(
    '/tasks/',
    input,
  )

  return data
}

export async function updateTask(
  id: string,
  input: Partial<CreateTaskInput>,
) {
  const { data } = await http.patch<Task>(
    `/tasks/${id}/`,
    input,
  )

  return data
}

export async function deleteTask(id: string) {
  await http.delete(`/tasks/${id}/`)
}
```

API 层只关心接口请求，不处理 React 状态、缓存和组件渲染。

### 9.6 前后端请求代理

开发环境可以通过 Vite Proxy 将 `/api` 请求转发至 Django。

```ts
// vite.config.ts

import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tailwindcss(),
    tanstackStart(),
    viteReact(),
  ],

  resolve: {
    alias: {
      '@': new URL('./src', import.meta.url).pathname,
    },
  },

  server: {
    port: 3000,

    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
    },
  },
})
```

生产环境建议通过 Nginx 或统一网关实现同源访问。

前端使用相对地址 `/api/v1`，避免在业务代码中硬编码后端地址。

如果未来开启业务页面 SSR，需要额外实现服务端请求地址解析、Cookie 转发和请求级认证隔离，不能直接假设浏览器 Axios 配置在 Node.js 服务端同样可用。

### 9.7 OpenAPI 类型生成

后端通过 OpenAPI 提供接口契约，前端可以使用 `openapi-typescript` 自动生成 TypeScript 类型。

```text
lib/
├── http.ts
├── query-client.ts
├── error.ts
├── types.ts
└── api.generated.ts
```

```text
Django REST API
      ↓
OpenAPI Schema
      ↓
openapi-typescript
      ↓
TypeScript Types
      ↓
Feature API + Axios
```

减少前后端重复定义接口字段，降低接口变更导致的类型不一致问题。

当后端 OpenAPI 文档稳定后，再引入自动生成流程，不需要在项目初期额外建立 SDK 层。

## 十、企业级工程规范

### 10.1 代码规范

| 方面       | 推荐规范                            |
| -------- | ------------------------------- |
| 文件命名     | kebab-case，例如 `task-detail.tsx` |
| 组件命名     | PascalCase，例如 `TaskDetail`      |
| 函数命名     | camelCase                       |
| Hooks 命名 | `use` 前缀                        |
| Store 文件 | `xxx.store.ts` 或模块内 `store.ts`  |
| 路径别名     | `@/` 指向 `src/`                  |
| 类型检查     | TypeScript Strict Mode          |
| 代码检查     | ESLint                          |
| 代码格式化    | Prettier                        |
| 模块边界     | ESLint import restrictions      |
| 公共导出     | Feature `index.ts`              |
| 接口契约     | OpenAPI + TypeScript            |
| 数据校验     | Zod                             |
| 状态管理     | Zustand + TanStack Query        |

### 10.2 权限管理

采用 RBAC（Role-Based Access Control）权限模型。

权限相关代码归属于认证业务模块：

```text
features/auth/
├── components/
│   └── permission-guard.tsx
├── pages/
│   └── login-page.tsx
├── api.ts
├── queries.ts
├── mutations.ts
├── types.ts
├── schemas.ts
├── hooks.ts
├── permissions.ts
└── index.ts
```

前端负责菜单、路由及操作按钮的展示与交互控制；后端必须负责最终的接口权限和资源访问校验。

用户退出登录或切换账号时，需要清理对应的 TanStack Query 缓存及用户相关客户端状态。

### 10.3 测试体系

采用就近单元测试 + 集中式集成测试及 E2E 测试。

```text
src/
├── lib/
│   ├── format.ts
│   └── format.test.ts
│
└── features/
    └── tasks/
        ├── schemas.ts
        ├── schemas.test.ts
        └── components/
            ├── task-form.tsx
            └── task-form.test.tsx

tests/
├── e2e/
│   ├── login.spec.ts
│   ├── tasks.spec.ts
│   └── datasets.spec.ts
├── integration/
├── mocks/
│   ├── handlers.ts
│   └── server.ts
└── setup.ts
```

| 测试类型    | 工具                       | 测试内容             |
| ------- | ------------------------ | ---------------- |
| 单元测试    | Vitest                   | 工具函数、Schema、业务逻辑 |
| 组件测试    | Testing Library + Vitest | 组件渲染、用户交互        |
| 接口 Mock | MSW                      | 模拟后端 REST API    |
| 集成测试    | Vitest + MSW             | 多模块及数据交互         |
| E2E 测试  | Playwright               | 登录、创建任务等完整业务流程   |

### 10.4 CI/CD

1. **Install** — pnpm install
2. **Lint** — ESLint 代码检查
3. **Typecheck** — TypeScript 类型检查
4. **Test** — Vitest 自动化测试
5. **Build** — Vite 应用构建
6. **E2E** — Playwright 业务流程测试
7. **Deploy** — Docker 镜像构建及应用部署

对应的 `package.json` 脚本示例：

```json
{
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test"
  }
}
```

路由生成文件 `routeTree.gen.ts` 应当排除在手动格式化和常规 ESLint 检查之外。

CI 中需要确保路由树已生成，再执行 TypeScript 类型检查。

### 10.5 环境变量

```text
.env.example
.env.development
.env.production
.env.local
```

环境变量在 `lib/env.ts` 中按需进行统一校验。

```ts
// src/lib/env.ts

import { z } from 'zod'

const envSchema = z.object({
  VITE_APP_NAME: z.string().default('Admin Platform'),
  VITE_API_BASE_URL: z.string().default('/api/v1'),
})

export const env = envSchema.parse({
  VITE_APP_NAME: import.meta.env.VITE_APP_NAME,
  VITE_API_BASE_URL: import.meta.env.VITE_API_BASE_URL,
})
```

Axios 中可以通过 `env.VITE_API_BASE_URL` 替换固定的 `baseURL`。

注意，`VITE_` 前缀环境变量会暴露给浏览器，不允许存储数据库密码、API 私钥等服务端敏感信息。

## 十一、项目架构演进

### 11.1 第一阶段：轻量单应用架构

当前阶段采用以下结构即可：

```text
admin-frontend/
├── public/
├── src/
│   ├── routes/
│   ├── features/
│   ├── components/
│   ├── hooks/
│   ├── stores/
│   ├── lib/
│   ├── styles/
│   ├── router.tsx
│   └── routeTree.gen.ts
├── tests/
└── ...
```

特点是目录简单、职责清晰、开发效率高，适用于当前单个管理平台。

### 11.2 第二阶段：复杂业务模块扩展

当业务模块复杂度增加时，允许模块内部继续细分。

```text
features/
└── simulation/
    ├── components/
    ├── pages/
    ├── api/
    │   ├── jobs.ts
    │   └── workers.ts
    ├── queries/
    │   ├── keys.ts
    │   ├── jobs.ts
    │   └── workers.ts
    ├── hooks/
    ├── types.ts
    ├── schemas.ts
    └── index.ts
```

基础设施层也可以按需扩展：

```text
lib/
├── http/
│   ├── client.ts
│   ├── interceptors.ts
│   ├── error.ts
│   └── index.ts
├── query-client.ts
├── websocket.ts
├── sse.ts
├── env.ts
├── types.ts
└── utils.ts
```

只在出现实际复杂度之后拆分，避免一次性引入过多基础设施。

### 11.3 第三阶段：Monorepo 架构

如果未来管理平台与数据采集客户端需要共享 UI、API SDK 及业务类型，可以演进为 Monorepo。

```text
admin-workspace/
├── apps/
│   ├── web/                     # 管理平台
│   └── collection-client/       # 数据采集客户端
│
├── packages/
│   ├── ui/                      # 共享 UI 组件
│   ├── api-client/              # 公共 API SDK
│   ├── types/                   # 共享类型
│   ├── utils/                   # 公共工具
│   ├── eslint-config/
│   └── tsconfig/
│
├── pnpm-workspace.yaml
├── turbo.json
└── package.json
```

此时可以使用 pnpm Workspace + Turborepo 管理多个应用及共享依赖。

当前阶段没有必要提前使用 Monorepo。

## 十二、最终架构总结

### 12.1 核心技术栈

```text
应用框架       TanStack Start
构建工具       Vite
UI 框架        React 19
开发语言       TypeScript
路由管理       TanStack Router
UI 组件        shadcn/ui
样式管理       Tailwind CSS
客户端状态     Zustand
服务端状态     TanStack Query
HTTP 请求      Axios
数据校验       Zod
表单管理       React Hook Form
表格管理       TanStack Table
接口契约       OpenAPI
后端服务       Django REST API
包管理         pnpm
代码规范       ESLint + Prettier
自动化测试     Vitest + Playwright
```

### 12.2 最终核心目录

```text
src/
├── routes/            # 路由层
├── features/          # 业务层
├── components/        # 公共组件层
├── hooks/             # 公共逻辑层
├── stores/            # 客户端状态层
├── lib/               # 基础设施层
├── styles/            # 设计系统
├── router.tsx
└── routeTree.gen.ts
```

### 12.3 最终业务模块模板

```text
features/
└── module-name/
    ├── components/
    ├── pages/
    ├── api.ts
    ├── queries.ts
    ├── mutations.ts
    ├── types.ts
    ├── schemas.ts
    └── index.ts
```

业务 Hooks、Store、Constants、Utils 根据实际需求增加。

### 12.4 技术职责边界

| 技术 | 职责 |
| --- | --- |
| TanStack Start | 应用框架 |
| TanStack Router | 路由 |
| Features | 业务逻辑 |
| React | 视图 |
| shadcn/ui | 组件 |
| Tailwind CSS | 样式 |
| Zustand | 客户端交互状态 |
| TanStack Query | 服务端数据与缓存 |
| Axios | HTTP 请求 |
| Django | 后端业务与权限 |

### 12.5 架构设计原则

**业务模块化、目录扁平化、组件分层化、状态独立化、请求标准化、工程规范化。**

不追求复杂的架构形式，而是通过明确的职责边界、统一的代码规范以及按需扩展的目录结构，保证项目的开发效率、可维护性、可扩展性和长期稳定性。

其中，第一阶段采用业务页面 CSR、Django REST Framework 风格分页、同源 API 代理和单应用仓库是推荐的实施决策，并非框架强制要求。具体认证方式和后端接口契约仍需结合实际服务确定，以上代码为架构参考示例，尚未在完整项目中进行编译及集成验证。

## 参考文档

- [TanStack Start：TanStack Query 集成](https://tanstack.com/start/latest/docs/framework/react/guide/tanstack-query)
- [TanStack Start：选择性 SSR](https://tanstack.com/start/latest/docs/framework/react/guide/selective-ssr)
- [shadcn/ui：TanStack Start 安装](https://ui.shadcn.com/docs/installation/tanstack)
