# TanStack Start 企业级前端架构与目录设计

基于 **TanStack Start + React 19 + TypeScript + shadcn/ui + Zustand + TanStack Query**，推荐采用：

**Feature-Based Architecture（业务模块化架构）+ Layered Architecture（分层架构）**。

相比传统的按照 `components`、`hooks`、`services`、`utils` 集中存放所有代码的方式，这种架构更加适合中大型管理平台、复杂业务系统以及多人协作开发，能够有效控制业务模块之间的耦合。

## 一、技术栈选型

| 技术                  | 定位      | 核心职责                        |
| ------------------- | ------- | --------------------------- |
| TanStack Start      | 应用框架    | SSR、应用生命周期、Server Functions |
| TanStack Router     | 路由管理    | 文件路由、路由守卫、类型安全导航            |
| React 19            | UI 框架   | 组件化、视图渲染                    |
| TypeScript          | 类型系统    | 类型安全、接口约束                   |
| Vite                | 构建工具    | 开发服务器、构建、热更新                |
| shadcn/ui           | UI 组件体系 | 基础组件、设计系统                   |
| Tailwind CSS        | 样式系统    | 原子化 CSS、主题管理                |
| Zustand             | 客户端状态   | 全局交互状态、用户偏好                 |
| TanStack Query      | 服务端状态   | 请求、缓存、轮询、数据同步               |
| Zod                 | 数据校验    | 表单、路由参数、接口数据校验              |
| React Hook Form     | 表单管理    | 复杂表单与校验                     |
| TanStack Table      | 表格管理    | 分页、排序、筛选                    |
| Vitest + Playwright | 测试体系    | 单元测试、端到端测试                  |
| pnpm                | 包管理     | 依赖管理、工作空间                   |

其中，Zod、React Hook Form、TanStack Table 和测试工具属于推荐补充选型，并非框架的强制依赖。

## 二、整体架构

架构的核心原则是：

- `routes` 负责路由和页面组织，不承载复杂业务逻辑。
- `features` 负责独立业务领域，形成高内聚的模块。
- `components` 负责跨业务复用的公共 UI。
- `TanStack Query` 管理来自后端的业务数据。
- `Zustand` 管理纯前端交互状态。
- `lib` 提供统一的底层基础设施。

TanStack Start 本身基于 TanStack Router，支持类型安全的文件路由、数据预加载和 SSR，因此不需要再引入 React Router。

## 三、完整项目目录结构

推荐先采用单应用仓库（Single Repository），不必一开始就引入 Monorepo。随着业务规模增长，可以再将公共组件和 SDK 拆分为独立 Package。

```text
enterprise-web/
├── public/                       # 公共静态资源
│
├── src/
│   ├── routes/                   # TanStack 文件路由
│   │   ├── __root.tsx             # 根路由、全局 Provider
│   │   ├── index.tsx              # 首页入口
│   │   ├── _auth/
│   │   │   ├── route.tsx          # 登录布局
│   │   │   └── login.tsx
│   │   └── _app/
│   │       ├── route.tsx          # 主布局、登录校验
│   │       ├── dashboard.tsx
│   │       ├── tasks/
│   │       │   ├── index.tsx
│   │       │   ├── create.tsx
│   │       │   └── $taskId.tsx
│   │       ├── datasets/
│   │       │   ├── index.tsx
│   │       │   └── $datasetId.tsx
│   │       ├── devices/
│   │       │   └── index.tsx
│   │       └── settings/
│   │           ├── index.tsx
│   │           ├── users.tsx
│   │           └── roles.tsx
│   │
│   ├── features/                 # 核心业务模块
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── tasks/
│   │   ├── datasets/
│   │   ├── devices/
│   │   └── settings/
│   │
│   ├── components/               # 全局公共组件
│   │   ├── ui/                   # shadcn/ui 基础组件
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── table.tsx
│   │   │   ├── select.tsx
│   │   │   └── sidebar.tsx
│   │   ├── common/               # 通用组合组件
│   │   │   ├── data-table/
│   │   │   ├── search-input.tsx
│   │   │   ├── status-badge.tsx
│   │   │   ├── confirm-dialog.tsx
│   │   │   ├── empty-state.tsx
│   │   │   ├── loading-state.tsx
│   │   │   └── error-state.tsx
│   │   └── layouts/              # 布局组件
│   │       ├── app-layout.tsx
│   │       ├── auth-layout.tsx
│   │       ├── app-sidebar.tsx
│   │       ├── app-header.tsx
│   │       └── page-container.tsx
│   │
│   ├── stores/                   # 全局 Zustand Store
│   │   ├── app.store.ts
│   │   ├── theme.store.ts
│   │   └── preferences.store.ts
│   │
│   ├── hooks/                    # 公共 Hooks
│   │   ├── use-debounce.ts
│   │   ├── use-mobile.ts
│   │   ├── use-disclosure.ts
│   │   └── use-permission.ts
│   │
│   ├── lib/                      # 基础设施
│   │   ├── http/
│   │   │   ├── client.ts
│   │   │   ├── error.ts
│   │   │   └── types.ts
│   │   ├── query/
│   │   │   └── query-client.ts
│   │   ├── auth/
│   │   │   └── permissions.ts
│   │   ├── storage.ts
│   │   ├── logger.ts
│   │   └── utils.ts
│   │
│   ├── server/                   # 可选：Start 服务端基础设施
│   │   ├── auth/
│   │   │   └── session.server.ts
│   │   ├── http/
│   │   │   └── client.server.ts
│   │   └── middleware/
│   │       └── auth.ts
│   │
│   ├── providers/                # 全局 Provider
│   │   ├── app-provider.tsx
│   │   ├── theme-provider.tsx
│   │   └── store-provider.tsx
│   │
│   ├── config/                   # 应用配置
│   │   ├── app.ts
│   │   ├── env.ts
│   │   └── navigation.ts
│   │
│   ├── types/                    # 全局通用类型
│   │   ├── api.ts
│   │   └── common.ts
│   │
│   ├── utils/                    # 无业务依赖的纯工具函数
│   │   ├── format-date.ts
│   │   ├── format-number.ts
│   │   └── format-size.ts
│   │
│   ├── styles/
│   │   ├── globals.css
│   │   └── theme.css
│   │
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── router.tsx                # Router 实例初始化
│   └── routeTree.gen.ts           # 自动生成的路由树
│
├── tests/
│   ├── e2e/
│   ├── integration/
│   ├── mocks/
│   └── setup.ts
│
├── docs/
│   ├── architecture.md
│   └── development.md
│
├── scripts/
├── .github/workflows/
├── .env.example
├── .gitignore
├── .prettierrc
├── eslint.config.js
├── components.json               # shadcn/ui 配置
├── vite.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── tsconfig.json
├── package.json
├── pnpm-lock.yaml
├── Dockerfile
└── README.md
```

其中 `src/routes/`、`router.tsx`、`routeTree.gen.ts` 是 TanStack Start 的核心目录及文件，其余部分都是根据企业级项目的维护需求进行的架构设计。

## 四、核心业务模块设计（Features）

`features` 是整个项目最重要的目录。

每个业务模块应该拥有自己的组件、接口、状态、类型和业务逻辑，而不是将它们分散到全局目录。

以任务管理模块为例：

```text
features/
└── tasks/
    ├── api/
    │   ├── tasks.api.ts          # API 请求定义
    │   └── tasks.server.ts       # 可选：Server Functions
    │
    ├── queries/
    │   ├── tasks.keys.ts         # Query Key 工厂
    │   ├── tasks.queries.ts      # 查询配置
    │   └── tasks.mutations.ts    # 创建、修改、删除
    │
    ├── components/
    │   ├── task-table.tsx
    │   ├── task-columns.tsx
    │   ├── task-filter.tsx
    │   ├── task-form.tsx
    │   ├── task-status.tsx
    │   ├── task-detail.tsx
    │   └── task-create-dialog.tsx
    │
    ├── pages/
    │   ├── task-list-page.tsx
    │   ├── task-create-page.tsx
    │   └── task-detail-page.tsx
    │
    ├── hooks/
    │   └── use-task-actions.ts
    │
    ├── stores/
    │   └── task-ui.store.ts
    │
    ├── schemas/
    │   ├── task.schema.ts
    │   └── task-search.schema.ts
    │
    ├── types/
    │   └── task.types.ts
    │
    ├── utils/
    │   └── task-format.ts
    │
    ├── constants.ts
    └── index.ts                  # 模块公共导出
```

### 模块内部职责

| 目录           | 职责                        |
| ------------ | ------------------------- |
| `api`        | 与后端接口交互                   |
| `queries`    | TanStack Query 查询、缓存及更新策略 |
| `components` | 当前业务专属组件                  |
| `pages`      | 页面级业务组件及组合逻辑              |
| `hooks`      | 可复用业务逻辑                   |
| `stores`     | 当前模块的客户端共享状态              |
| `schemas`    | Zod 数据校验                  |
| `types`      | 当前业务模块的类型                 |
| `utils`      | 当前业务模块的工具函数               |
| `index.ts`   | 对外暴露模块公共能力                |

不是每个模块都需要创建所有目录。简单模块可以只有 `api.ts`、`queries.ts`、`types.ts` 和 `components/`，避免过度设计。

### 模块依赖关系

例如，任务模块可以使用公共 `DataTable`，但公共 `DataTable` 不应该依赖任务模块。

不同 Feature 之间原则上保持独立。确实需要跨模块调用时，通过模块的公共导出接口进行访问，避免深层目录之间相互引用。

## 五、TanStack Start 路由设计

采用文件路由 + Pathless Layout（无路径布局路由）。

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
| `_auth/login.tsx`        | `/login`        |
| `_app/dashboard.tsx`     | `/dashboard`    |
| `_app/tasks/index.tsx`   | `/tasks`        |
| `_app/tasks/create.tsx`  | `/tasks/create` |
| `_app/tasks/$taskId.tsx` | `/tasks/123`    |

`_auth` 和 `_app` 不会出现在 URL 中，但可以提供独立布局和路由守卫。`$taskId` 表示动态路由参数。

**Auth Layout**

登录、认证页面

**App Layout**

导航栏、侧边栏、业务页面

### 路由层保持轻量

```tsx
// src/routes/_app/tasks/index.tsx

import { createFileRoute } from '@tanstack/react-router'
import { TaskListPage } from '@/features/tasks'

export const Route = createFileRoute('/_app/tasks/')({
  component: TaskListPage,
})
```

路由层主要负责 `beforeLoad`、`loader`、`validateSearch`、页面入口和路由级错误处理，具体业务逻辑交给 Feature。

## 六、状态管理设计

这是整套架构中非常关键的部分。

**不要把所有状态都放进 Zustand。** 应当根据状态的来源和生命周期选择管理方式。

| 用什么 | 管什么 |
| --- | --- |
| **TanStack Query** | **服务端状态**：任务列表、设备信息、用户信息、运行结果和统计数据。 |
| **Zustand** | **全局客户端状态**：侧边栏、主题和跨组件共享的界面偏好。 |
| **TanStack Router** | **URL 状态**：分页、搜索关键词、筛选条件和需要分享的标签页。 |
| **React `useState`** | **组件局部状态**：弹窗开关、悬停和临时输入。 |
| **React Hook Form** | **表单状态**：表单数据、校验结果和提交状态。 |

### 6.1 Zustand 设计

全局 Store 和业务 Store 分离。

```text
src/stores/
├── app.store.ts
├── theme.store.ts
└── preferences.store.ts

src/features/tasks/stores/
└── task-ui.store.ts
```

例如：

```tsx
// stores/app.store.ts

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

组件通过 Selector 获取需要的状态，减少不必要的重新渲染。

```tsx
const collapsed = useAppStore(
  (state) => state.sidebarCollapsed
)
```

上述模块级 Store 适用于纯客户端 UI 状态。如果 Store 参与 SSR 并包含请求级或用户级数据，应使用 Store Factory + Context Provider 实现实例隔离，避免不同用户之间共享服务端状态。

### 6.2 TanStack Query 设计

每个业务模块管理自己的 Query Keys、Queries 和 Mutations。

```tsx
// features/tasks/queries/tasks.keys.ts

import type { TaskFilters } from '../types/task.types'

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
```

统一定义查询配置：

```tsx
// features/tasks/queries/tasks.queries.ts

import { queryOptions } from '@tanstack/react-query'
import { taskKeys } from './tasks.keys'
import { listTasks, getTask } from '../api/tasks.api'
import type { TaskFilters } from '../types/task.types'

export const taskQueries = {
  list: (filters: TaskFilters) =>
    queryOptions({
      queryKey: taskKeys.list(filters),
      queryFn: () => listTasks(filters),
      staleTime: 30_000,
    }),

  detail: (id: string) =>
    queryOptions({
      queryKey: taskKeys.detail(id),
      queryFn: () => getTask(id),
    }),
}
```

组件使用：

```tsx
const { data, isPending, error } = useQuery(
  taskQueries.list(filters)
)
```

创建任务后自动刷新任务列表：

```tsx
// features/tasks/queries/tasks.mutations.ts

import {
  useMutation,
  useQueryClient,
} from '@tanstack/react-query'

import { createTask } from '../api/tasks.api'
import { taskKeys } from './tasks.keys'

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

整个过程中不需要使用 Zustand 保存任务列表，也不需要通过 `useEffect` 手动同步数据。

### 6.3 数据更新流程

1. 用户点击创建任务
2. 调用 `useMutation`
3. API Client 请求后端接口
4. 后端创建任务并返回结果
5. `invalidateQueries` 使任务列表缓存失效
6. TanStack Query 自动重新获取活跃查询的数据
7. React 更新页面

## 七、TanStack Router 与 TanStack Query 集成

两者结合使用，而不是分别实现两套数据缓存。

### 7.1 QueryClient 工厂

```tsx
// src/lib/query/query-client.ts

import { QueryClient } from '@tanstack/react-query'

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        gcTime: 5 * 60 * 1000,
        retry: 1,
        refetchOnWindowFocus: true,
      },
      mutations: {
        retry: 0,
      },
    },
  })
}
```

### 7.2 Router 初始化

```tsx
// src/router.tsx

import { createRouter } from '@tanstack/react-router'
import {
  setupRouterSsrQueryIntegration,
} from '@tanstack/react-router-ssr-query'

import { routeTree } from './routeTree.gen'
import { createQueryClient } from '@/lib/query/query-client'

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

根路由通过 `createRootRouteWithContext` 声明 `queryClient: QueryClient` 类型。

SSR 环境下必须在 `getRouter()` 内创建 QueryClient，不能在模块顶层创建一个服务端全局单例。默认情况下，SSR 集成负责挂载 `QueryClientProvider` 并序列化和恢复缓存。如果应用已自行提供 Provider，可设置 `wrapQueryClient: false`，并复用同一实例。

### 7.3 路由预加载数据

此示例使用 TanStack Query v5.102 或更新版本的 `queryClient.query()`。组件应复用同一组查询配置和 Query Key。

```tsx
// routes/_app/tasks/$taskId.tsx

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

这样可以实现路由预加载、数据缓存复用、SSR 数据恢复，并减少页面加载时的请求瀑布。

需要注意的是，Loader 在服务端和客户端都可能执行。因此涉及服务端密钥、内部接口或会话的请求，应放在 Server Function 等明确的服务端边界内。

## 八、shadcn/ui 组件体系设计

建议采用四级组件体系。

| 层级 | 职责和示例 |
| --- | --- |
| **L4 · 页面组合** | `features/tasks/pages/`：TaskListPage、TaskDetailPage。 |
| **L3 · 业务组件** | `features/tasks/components/`：TaskForm、TaskTable、TaskStatus。 |
| **L2 · 公共组合组件** | `components/common/`：DataTable、PageHeader、ConfirmDialog。 |
| **L1 · 基础组件** | `components/ui/`：Button、Input、Dialog、Select。 |

shadcn/ui 的优势是组件源码直接归属于项目，可以根据企业内部设计规范进行定制。其官方 TanStack Start 安装方式也支持 `components/ui` 的组织形式。

### 主题设计

```text
styles/
├── globals.css
└── theme.css
```

统一管理 Design Tokens：

```css
/* theme.css */

:root {
  --radius: 0.5rem;

  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);

  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);

  --success: oklch(0.65 0.17 150);
  --warning: oklch(0.75 0.15 80);
  --danger: oklch(0.58 0.22 25);
}
```

通过 Tailwind CSS 的主题映射和 CSS Variables，实现暗黑模式、品牌主题以及统一的状态色、间距和圆角规范。

## 九、API 请求层设计

如果后端采用独立的 Django REST API，建议明确前后端的职责。

TanStack Start 不需要再实现一套完整的后端业务系统。

### 请求相关职责划分

| 模块                    | 职责               |
| --------------------- | ---------------- |
| `lib/http/client.ts`  | 请求封装、超时、响应处理     |
| `lib/http/error.ts`   | 统一 HTTP 错误类型     |
| `features/*/api/`     | 具体业务 API         |
| `features/*/queries/` | 缓存、请求生命周期管理      |
| `server/http/`        | 服务端请求转发、内部地址访问   |
| `server/auth/`        | 服务端会话和认证         |
| Django                | 业务逻辑、数据存储、最终权限验证 |

对于 Django REST API，建议进一步使用 OpenAPI 生成 TypeScript 接口类型，减少前后端接口定义不一致的问题。

如果只是内部管理平台，浏览器直接通过同源反向代理访问后端也可以，不必强制引入 BFF。但需要明确 SSR 下的请求地址、Cookie 转发和认证策略。

## 十、企业级工程规范

| 方面       | 推荐设计                            |
| -------- | ------------------------------- |
| 文件命名     | kebab-case，例如 `task-detail.tsx` |
| 组件命名     | PascalCase，例如 `TaskDetail`      |
| Hooks 命名 | use 前缀                          |
| 路径别名     | `@/` 指向 `src/`                  |
| 类型检查     | TypeScript Strict Mode          |
| 代码规范     | ESLint + Prettier               |
| 模块边界     | ESLint import restrictions      |
| 接口契约     | OpenAPI + TypeScript + Zod      |
| 用户认证     | Session / HttpOnly Cookie 等     |
| 权限控制     | RBAC + 后端权限验证                   |
| 异常处理     | Error Boundary + API Error      |
| 请求缓存     | TanStack Query                  |
| 单元测试     | Vitest                          |
| 接口 Mock  | MSW                             |
| E2E 测试   | Playwright                      |
| CI/CD    | Lint → Typecheck → Test → Build |
| 部署       | Docker + CI/CD                  |

尤其要避免全局 `utils`、`hooks` 和 `types` 成为杂物目录。只有真正跨业务复用的内容才应该提升到公共层。

对于 SSR 应用，还要特别关注服务端实例隔离、Hydration 一致性、敏感环境变量保护以及用户切换时的缓存清理。

## 十一、是否需要 Monorepo？

对于单个企业级管理平台，Feature-Based 单仓库结构已经足够。

如果后续需要同时维护管理平台、数据采集客户端、共享组件库或其他应用，可以演进为：

```text
workspace/
├── apps/
│   ├── web/                    # TanStack Start 管理平台
│   └── collection-client/      # 数据采集客户端
│
├── packages/
│   ├── ui/                     # 共享 UI 组件
│   ├── api-client/             # 共享 API SDK
│   ├── types/                  # 共享类型
│   ├── utils/                  # 共享工具
│   ├── eslint-config/
│   └── tsconfig/
│
├── pnpm-workspace.yaml
├── turbo.json
└── package.json
```

此时可以使用 pnpm Workspace + Turborepo 管理多个应用及公共依赖。

## 十二、最终推荐

如果目标是从零搭一个数据管理后台，可以先采用下面的目录，再按实际规模扩展：

```text
src/
├── routes/         # 路由层
├── features/       # 业务层
├── components/     # 公共组件层
├── stores/         # 客户端状态层
├── hooks/          # 公共逻辑层
├── lib/            # 基础设施层
├── server/         # 可选服务端能力
├── providers/      # 应用上下文
├── config/         # 配置层
├── types/          # 公共类型
├── utils/          # 工具函数
├── styles/         # 设计系统
├── assets/         # 静态资源
├── router.tsx
└── routeTree.gen.ts
```

这套架构不强制使用 DDD、Clean Architecture 或完整的 Feature-Sliced Design，而是吸收其模块化、分层和依赖隔离的思想，在开发效率与长期维护之间取得平衡。

最重要的是明确五个边界：

**Router 管导航，Feature 管业务，Query 管数据，Zustand 管交互，shadcn/ui 管组件。**

以上是一套推荐架构方案，并非 TanStack Start 官方强制目录规范；代码片段为架构示例，尚未在完整项目中进行编译验证。

## 参考文档

- [TanStack Start：TanStack Query 集成](https://tanstack.com/start/latest/docs/framework/react/guide/tanstack-query)
- [TanStack Router：路由设计与无路径布局](https://tanstack.com/router/latest/docs/routing/routing-concepts)
- [shadcn/ui：TanStack Start 安装](https://ui.shadcn.com/docs/installation/tanstack)
