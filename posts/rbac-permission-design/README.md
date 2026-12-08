# RBAC 权限设计：Django 授权、React 权限组件与菜单

管理后台的权限设计，先回答两个问题：**用户能做什么？能对哪些数据做？** 角色负责前者，数据范围负责后者。菜单和按钮是界面提示，真正的授权由后端执行。

以一个数据采集后台为例：采集员可以领取作业，质检员可以提交质检结果。一个人也可以在项目 A 做质检、在项目 B 做采集，但这不意味着他有权在项目 B 提交质检结果。

## 1. Django 领域模型

| 对象 | 职责 | 示例 |
| --- | --- | --- |
| User | 系统中的用户 | 采集员小林 |
| Role | 一组可分配的职责 | 采集员、质检员 |
| Permission | 一个具体业务动作 | `collection:claim`、`quality:inspect` |
| RolePermission | 角色与权限的关联 | 质检员拥有 `quality:inspect` |
| UserRole | 用户与角色的关联，可带授权范围 | 小林在项目 A 是质检员 |
| Menu | 前端导航配置，不是授权数据 | 「数据集」指向 `/datasets` |

**怎么选模型？** 如果角色全局生效，先用 Django 自带的 Group 和 Permission，不必重建同一套模型。需要按项目分配时，再引入带 `project_id` 的角色分配关系；如果要支持全局角色，显式建模全局授权，不要把找不到范围解释为全局。

有多个角色时，允许条件是：**至少有一条有效授权同时覆盖该操作和目标资源**。不要先合并全部权限，再单独合并全部项目；那会把项目 A 的质检权限带到项目 B。

```text
apps/
├── accounts/    # 用户、登录、当前用户
├── iam/         # 角色、权限、授权关系、策略
├── projects/    # 项目与成员
└── datasets/    # 数据集、Episode 及相关接口
```

## 2. DRF：操作校验与数据过滤都要做

| 请求 | 要检查什么 |
| --- | --- |
| 列表、搜索、计数 | 对应的读取权限；先按可读范围过滤，再查询和分页 |
| 详情、修改、删除 | 当前动作的权限，以及目标对象所属范围 |
| 新建 | 用户是否对请求指定的目标项目有创建权限 |
| 回放、导出等自定义动作 | 该动作的权限和目标对象范围；不能只校验登录 |

例如，给 ViewSet 的 `list / retrieve / create / update / partial_update / destroy` 映射清晰的业务权限编码，未配置的受保护动作默认拒绝。权限服务集中计算范围，视图用 `get_queryset()` 限制可见对象；创建和变更项目归属时，还要检查目标项目。DRF 不会把对象级权限自动逐条应用到列表。

如果用短期签名 URL 播放媒体，应在签发或续签前查权限。撤销角色可以阻断新链接的签发，但不代表已发链接立即失效；把这两件事分开验收。

## 3. API 怎么拆

以下是接口示例，不依赖具体项目。若权限按项目生效，`/auth/me` 返回当前项目的有效权限；请求换项目后重取，后端自行验证请求中的项目身份和访问权限。

| 方法与路径 | 用途 |
| --- | --- |
| `GET /api/v1/auth/me` | 返回当前用户、当前项目和有效权限编码 |
| `GET /api/v1/iam/roles` | 查询角色 |
| `GET /api/v1/iam/permissions` | 获取按模块分组的权限目录 |
| `PUT /api/v1/iam/roles/{id}/permissions` | 整体替换指定角色的权限 |
| `PUT /api/v1/iam/users/{id}/roles` | 在明确的授权范围内替换用户角色 |

```json
{
  "user": { "id": 42, "username": "lin" },
  "project_id": 7,
  "permissions": ["dataset:read", "collection:claim"]
}
```

配置角色和分配角色本身也需要授权：管理员只能在可管理范围内授予允许委派的权限。用事务保存变更，并记录操作者、目标和修改前后的值。角色变化后刷新前端权限数据；不要把登录时写进令牌的权限当成永久授权。

## 4. React：Permission 组件只做一件事

让组件读取 `/auth/me` 对应的会话状态，判断一个权限编码。先不要加 `any`、`all`、复杂回退逻辑。这里的 `useAuthStore` 是项目对当前会话状态的封装；未登录、切换项目或权限尚未载入时，权限列表为空。

```tsx
import type { ReactNode } from "react";
import { useAuthStore } from "@/stores/auth.store";

export function Permission({
  code,
  children,
}: {
  code: string;
  children: ReactNode;
}) {
  const allowed = useAuthStore((state) => state.permissions.includes(code));
  return allowed ? <>{children}</> : null;
}
```

```tsx
<Permission code="dataset:create">
  <Button>新建数据集</Button>
</Permission>
```

菜单配置放在 `navigation.ts`，每个叶子入口可声明一个权限，例如 `{ title: "数据集", to: "/datasets", permission: "dataset:read" }`。用同一份有效权限过滤叶子，把过滤后没有子项的分组隐藏。TanStack Router 的 `beforeLoad` 处理直接输入地址的页面体验；不管菜单是否可见，API 都独立授权。

## 5. 上线前跑四个用例

| 场景 | 预期 |
| --- | --- |
| 只有读取权限 | 看得到数据集，不能创建；直接请求创建接口也会被拒绝 |
| 在项目 A 有质检角色，在 B 只有采集角色 | 可在 A 提交质检，不可在 B 提交；列表和计数也不能越界 |
| 没有访问数据集 B 的权限，但知道它的 ID | 不返回 B 的详情、Episode 或播放链接 |
| 管理员撤销角色 | 后端按新权限拒绝操作；前端刷新后收起入口；若存在已发签名链接，单独验证剩余可用时间 |

第一版可以从**固定权限编码、按动作校验、按范围过滤、静态菜单和一个简单组件**开始。有委派、项目隔离或更细粒度的业务要求时，再扩展模型和配置界面。

参考：[Django 用户组与权限](https://docs.djangoproject.com/en/5.2/topics/auth/default/#groups) · [DRF 对象级权限限制](https://www.django-rest-framework.org/api-guide/permissions/#limitations-of-object-level-permissions) · [TanStack Router 路由守卫](https://tanstack.com/router/latest/docs/guide/authenticated-routes)
