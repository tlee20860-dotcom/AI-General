# WF-SQL (p93 資料庫建置腳本)

用途：記錄本專案 Supabase (PostgreSQL) 的完整建表、欄位變更與 RLS 權限腳本。
下一手 AI 或開發者可直接複製此區塊至 Supabase SQL Editor 執行，即可無痛還原 100% 的資料庫結構。
安全模型：D-93-007（family_members 對應表，2026-12-17 起）。Auth 設定須另行確認：公開 sign-up 關閉、anonymous sign-ins 關閉。

---

## 一、完整建置腳本（請依序執行）

```sql
-- 1. 啟用 UUID 擴充
create extension if not exists "uuid-ossp";

-- ==========================================
-- 2. 建立基礎資料表
-- ==========================================

-- 家庭
create table if not exists families (
    id uuid primary key default uuid_generate_v4(),
    name text not null,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- 帳戶與家庭對應（授權核心；RLS 開啟且不建 policy，經 API 不可讀寫）
create table if not exists family_members (
    family_id uuid not null references families(id) on delete cascade,
    user_id uuid not null references auth.users(id) on delete cascade,
    role text not null default 'member',
    created_at timestamp with time zone default timezone('utc'::text, now()),
    primary key (family_id, user_id)
);

-- 家庭成員
create table if not exists members (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    name text not null,
    role text default 'member',
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- 支出分類
create table if not exists expense_categories (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    name text not null,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- ==========================================
-- 3. 銀行與收支表
-- ==========================================

-- 固定支出模板
create table if not exists fixed_expenses (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    name text not null,
    amount numeric not null,
    payer_name text,
    category_name text,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- 支出流水
create table if not exists expenses (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    year_month text not null,
    name text not null,
    amount numeric not null,
    payer_name text,
    category_name text,
    status text default '未處理',
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- 收入流水
create table if not exists incomes (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    year_month text not null,
    name text not null,
    amount numeric not null,
    member_name text,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- 每月銀行結餘 (對帳用；actual_balance 為月初實際結餘)
create table if not exists monthly_balances (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    year_month text not null,
    actual_balance numeric default 0,
    created_at timestamp with time zone default timezone('utc'::text, now()),
    unique(family_id, year_month)
);

-- 銀行帳戶
create table if not exists bank_accounts (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    name text not null,
    initial_balance numeric default 0,
    initial_month text,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- ==========================================
-- 4. 保險模組
-- ==========================================

create table if not exists insurance_policies (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    name text not null,
    company text,
    start_date date not null,
    payment_freq text not null,
    premium_amount numeric not null,
    monthly_average numeric not null,
    total_years integer not null,
    type text default 'normal',
    created_at timestamp with time zone default timezone('utc'::text, now())
);

create table if not exists insurance_payments (
    id uuid primary key default uuid_generate_v4(),
    policy_id uuid references insurance_policies(id) on delete cascade,
    year_month text not null,
    status text default '未轉',
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- ==========================================
-- 5. 基金模組
-- ==========================================

create table if not exists funds (
    id uuid primary key default uuid_generate_v4(),
    family_id uuid references families(id) on delete cascade,
    policy_id uuid references insurance_policies(id) on delete set null,
    name text not null,
    allocation_pct numeric default 0,
    manual_cost numeric default 0,
    withdrawn_amount numeric default 0,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

create table if not exists fund_snapshots (
    id uuid primary key default uuid_generate_v4(),
    fund_id uuid references funds(id) on delete cascade,
    year_month text not null,
    units numeric not null,
    nav numeric not null,
    exchange_rate numeric default 7.8,
    total_value_hkd numeric not null,
    created_at timestamp with time zone default timezone('utc'::text, now())
);

-- ==========================================
-- 6. 開啟 RLS 與權限設定（D-93-007 安全版）
-- ==========================================

alter table families enable row level security;
alter table family_members enable row level security;
alter table members enable row level security;
alter table expense_categories enable row level security;
alter table fixed_expenses enable row level security;
alter table expenses enable row level security;
alter table incomes enable row level security;
alter table monthly_balances enable row level security;
alter table bank_accounts enable row level security;
alter table insurance_policies enable row level security;
alter table funds enable row level security;
alter table insurance_payments enable row level security;
alter table fund_snapshots enable row level security;

-- 收回 anon 全部權限（未登入者不能讀寫任何資料表）
revoke all privileges on all tables in schema public from anon;
revoke all privileges on all sequences in schema public from anon;
revoke all privileges on all functions in schema public from anon;
alter default privileges in schema public revoke all on tables from anon;
alter default privileges in schema public revoke all on sequences from anon;
alter default privileges in schema public revoke all on functions from anon;

-- 家庭成員檢查函數（private schema，不經 Data API 暴露）
create schema if not exists private;
revoke all on schema private from public, anon;
grant usage on schema private to authenticated;

create or replace function private.is_family_member(target_family_id uuid)
returns boolean
language sql
stable
security definer
set search_path = ''
as $$
  select exists (
    select 1 from public.family_members fm
    where fm.family_id = target_family_id
      and fm.user_id = auth.uid()
  );
$$;

revoke all on function private.is_family_member(uuid) from public, anon;
grant execute on function private.is_family_member(uuid) to authenticated;

-- 12 表「Family members only」policy（family_members 不建 policy）
drop policy if exists "Family members only" on families;
create policy "Family members only" on families for all to authenticated using (private.is_family_member(id)) with check (private.is_family_member(id));

drop policy if exists "Family members only" on members;
create policy "Family members only" on members for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on expense_categories;
create policy "Family members only" on expense_categories for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on fixed_expenses;
create policy "Family members only" on fixed_expenses for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on expenses;
create policy "Family members only" on expenses for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on incomes;
create policy "Family members only" on incomes for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on monthly_balances;
create policy "Family members only" on monthly_balances for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on bank_accounts;
create policy "Family members only" on bank_accounts for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on insurance_policies;
create policy "Family members only" on insurance_policies for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on funds;
create policy "Family members only" on funds for all to authenticated using (private.is_family_member(family_id)) with check (private.is_family_member(family_id));

drop policy if exists "Family members only" on insurance_payments;
create policy "Family members only" on insurance_payments for all to authenticated using (exists (select 1 from insurance_policies p where p.id = policy_id and private.is_family_member(p.family_id))) with check (exists (select 1 from insurance_policies p where p.id = policy_id and private.is_family_member(p.family_id)));

drop policy if exists "Family members only" on fund_snapshots;
create policy "Family members only" on fund_snapshots for all to authenticated using (exists (select 1 from funds f where f.id = fund_id and private.is_family_member(f.family_id))) with check (exists (select 1 from funds f where f.id = fund_id and private.is_family_member(f.family_id)));

-- ==========================================
-- 7. 插入初始預設資料
-- ==========================================

insert into families (id, name) values ('00000000-0000-0000-0000-000000000001', '我的家庭')
on conflict do nothing;

insert into members (family_id, name) values ('00000000-0000-0000-0000-000000000001', '老公')
on conflict do nothing;

insert into members (family_id, name) values ('00000000-0000-0000-0000-000000000001', '老婆')
on conflict do nothing;

insert into members (family_id, name) values ('00000000-0000-0000-0000-000000000001', '家庭共用')
on conflict do nothing;

-- 8. 綁定 Auth 帳戶（先在 Dashboard 建立帳戶，再以 Email 對應插入，勿寫死 UUID）
insert into family_members (family_id, user_id, role)
select '00000000-0000-0000-0000-000000000001', id,
       case when email = 'admin@fs-app.com' then 'admin' else 'member' end
from auth.users
where email in ('admin@fs-app.com', 'ken@fs-app.com', 'mia@fs-app.com')
on conflict do nothing;
```

<!-- ═══ EOF ═══
F: AI-General/docs/p93/WF-SQL.md
V: 1797510503
W: ai-wa-fs-003
═══ -->
