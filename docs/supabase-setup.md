# Supabase 云端同步接入指南

配置计算器（`src/reporting/portfolio-allocation.html`）支持将当前配置保存到 [Supabase](https://supabase.com) 云端数据库，并在任意设备登录同一账号后加载。数据按用户隔离，受 Row Level Security（RLS）保护，**不会写入代码仓库**。

> 隐私：云端会存储你填入的真实持仓/配置数据。请仅使用你自己创建、私有的 Supabase 项目。

## 一、创建项目

1. 注册/登录 Supabase，新建一个 Project（免费额度足够个人使用）。
2. 记录项目区域；等待数据库初始化完成。

## 二、创建数据表与 RLS 策略

进入项目 **SQL Editor**，新建查询并执行以下 SQL：

```sql
create table if not exists public.portfolio_snapshots (
  user_id    uuid primary key references auth.users (id) on delete cascade,
  data       jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.portfolio_snapshots enable row level security;

create policy "own snapshot select" on public.portfolio_snapshots
  for select using (auth.uid() = user_id);

create policy "own snapshot insert" on public.portfolio_snapshots
  for insert with check (auth.uid() = user_id);

create policy "own snapshot update" on public.portfolio_snapshots
  for update using (auth.uid() = user_id) with check (auth.uid() = user_id);

create policy "own snapshot delete" on public.portfolio_snapshots
  for delete using (auth.uid() = user_id);
```

每个用户仅有一行（以 `user_id` 为主键），保存时执行 upsert 覆盖。

### 云端备份历史表（云端备份 / 云端恢复）

「云端备份」每次点击追加一条历史记录，「云端恢复」弹窗列出最近 10 次备份供选择还原。在同一 SQL Editor 中继续执行：

```sql
create table if not exists public.portfolio_backups (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null references auth.users (id) on delete cascade,
  data       jsonb not null,
  created_at timestamptz not null default now()
);

create index if not exists portfolio_backups_user_time
  on public.portfolio_backups (user_id, created_at desc);

alter table public.portfolio_backups enable row level security;

create policy "own backups select" on public.portfolio_backups
  for select using (auth.uid() = user_id);

create policy "own backups insert" on public.portfolio_backups
  for insert with check (auth.uid() = user_id);
```

备份记录只增不改（无 update / delete 策略）；恢复列表按 `created_at` 倒序取前 10 条。

## 三、获取 URL 与 anon key

进入 **Settings → API**：

- `Project URL`：形如 `https://abcd1234.supabase.co`
- 公开密钥：新版为 `publishable`（`sb_publishable_...`），旧版为 `anon public`。可安全嵌入前端（数据由 RLS 保护）

> ⚠️ 切勿把 `secret`（`sb_secret_...`）或旧版 `service_role` 密钥填入前端或提交到仓库——它会绕过 RLS。

## 四、填入配置并部署

编辑以下三个文件顶部的常量（保持一致）：`src/reporting/login.html`、`src/reporting/portfolio-allocation.html`、`index.html`：

```js
var SUPABASE_URL = "https://abcd1234.supabase.co";
var SUPABASE_PUBLISHABLE_KEY = "你的 publishable key（sb_publishable_...）";
```

然后提交并推送到 `main`，GitHub Pages 会自动重新构建：

```bash
git add index.html src/reporting/login.html src/reporting/portfolio-allocation.html
git commit -m "接入 Supabase 云端同步"
git push origin main
```

## 五、（可选）关闭邮箱确认，便于即时登录

默认情况下 Supabase 要求邮箱确认后才能登录。个人使用时可在
**Authentication → Providers → Email** 关闭 “Confirm email”，这样注册后即可直接登录。

同时建议在 **Authentication → URL Configuration** 把站点地址
`https://<你的用户名>.github.io/investment-portfolio/` 加入 Site URL / Redirect URLs。

> 重置密码 / 确认邮件的链接若未命中 Redirect URLs 白名单，会回跳到 Site URL 根路径。
> 站点入口（`index.html`）会自动把链接中的令牌转交登录页处理，重置密码流程不受影响。
> 邮件链接约 1 小时有效且仅可使用一次，过期后需在登录页重新发送重置邮件。

## 六、使用方式

1. 打开站点先进入[登录页](../src/reporting/login.html)：首次使用切到「注册」创建账号，之后用邮箱密码登录；登录成功后自动进入配置计算器。
2. 忘记密码可在登录页点击「忘记密码」，通过邮件链接设置新密码。
3. 登录后计算器自动从云端恢复配置；在「保存与导出」卡片点击 **保存到云端** 上传当前配置，其他设备登录后自动加载。「退出登录」也在该卡片。
4. **云端备份**：每次点击把当前配置追加为一条云端历史记录（不影响「保存到云端」的同步数据）。**云端恢复**：弹窗列出最近 10 次备份（时间、总资产、基金数），点击某条的「恢复」并确认后覆盖当前页面配置。
5. 未登录访问计算器会跳回登录页；认证服务不可用（未配置 / 网络受限）时，本地保存（浏览器 localStorage）与导出/导入 JSON/CSV 仍可正常使用。

## 中国大陆访问说明

Supabase 项目通常可从中国大陆访问，但延迟与稳定性因区域/网络而异，不保证始终可用。若连接困难，本地保存与导出文件仍是可靠的离线兜底方案。
