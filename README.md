# Overtime Tracker

A web app where staff log the hours they worked each week, and admins see the whole team's hours in one place and export them to Excel.

Before this, collecting hours meant chasing people for their times and copying them into a spreadsheet by hand. Now each person enters their own hours, and an admin downloads the team's week in one click, already in the payroll spreadsheet's layout.

<!-- Live site: add your Vercel link here -->

<p align="center">
  <img src="docs/admin-hours.png" alt="Admin view: everyone's hours for the week" width="720">
</p>

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Setup](#setup)
- [Deploying](#deploying)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)

## Features

### For staff
- **Sign in** with the email and password an admin set up for you. There is no public sign-up.
- **Enter times to the minute.** Press **+** on a day to add a start and end time. Add as many shifts per day as you need.
- **Live summary.** Your shifts and daily and weekly totals update as you type.
- **Save and come back.** Your week reloads the next time you sign in.
- **Browse past weeks** with the arrows above your summary.
- **Edit window.** You can edit the current week, and last week until Monday at 11:59 PM. Older weeks are view-only unless an admin unlocks them for you.
- **Works on phones.** The layout switches to full-width buttons and bottom sheets on small screens.

### For admins
- **Everyone's hours.** A card for each person with their shifts, daily totals, and weekly total, for any week.
- **Copy all as spreadsheet.** Copies the week as tab-separated text to paste into Excel or Google Sheets.
- **Download as Excel (.xlsx).** Saves `Employee Hours <week>.xlsx` with real Excel dates and times, so cells sort and add up.
- **Unlock past weeks.** Let chosen people edit a locked week, then lock it again.
- **Manage users.** Add, edit, and delete logins, set names and employee IDs, and reset passwords, all from the **Users** button.

## Screenshots

| Staff: weekly entry | Staff: on a phone |
| --- | --- |
| <img src="docs/staff-entry.png" alt="Weekly hours entry with summary" width="480"> | <img src="docs/staff-mobile.png" alt="Weekly hours entry on a phone" width="240"> |

| Admin: unlock a past week | Admin: manage users |
| --- | --- |
| <img src="docs/admin-unlock.png" alt="Allow edits for a locked week" width="480"> | <img src="docs/admin-users.png" alt="Users list with edit and delete buttons" width="400"> |

<details>
<summary>Sign-in screen</summary>
<img src="docs/sign-in.png" alt="Sign-in screen" width="600">
</details>

Screenshots use made-up sample data.

## How it works

### Weeks
- Weeks run **Sunday to Saturday**. The app opens on the current week.
- Staff can edit the current week. They can also edit last week until **Monday 11:59 PM**, so weekend shifts can be finished on Monday.
- After that the week locks. The lock is checked against the clock on every save, so a page left open still locks on time.
- An admin can unlock a locked week for specific people. Each unlock is a row in the `week_unlocks` table.

### How hours are stored
- Each person has **one row per week** in `weekly_hours`. Saving again updates that row instead of adding a new one.
- Each shift is stored as `day:startMinute-endMinute`. Day `0` is Sunday. For example, `1:540-1027` is Monday 9:00 AM to 5:07 PM.
- Older saves made in 15-minute blocks still load.
- Overlapping or touching shifts on the same day are merged before totals are added up.

### The Excel export
The download matches the layout of the existing **Employee Hours** payroll sheet:

| Employee Number | LastFirst | Date Worked | Time In | Time Out | Hours |
| --- | --- | --- | --- | --- | --- |
| 1042 | Lopez, Maria | 12/7/2026 | 9:00 AM | 5:00 PM | 8 |

- Weekday time between **9 AM and 5 PM** goes in the main list, with an **Hours** column.
- Time outside 9 to 5, and all weekend time, goes in a second list under **Additional Hours worked by employees:**. One shift can be split across both lists. For example, 8:00 AM to 5:30 PM becomes 9 to 5 in the main list, and 8 to 9 and 5 to 5:30 under additional hours.
- Rows are sorted by employee number, then name, then day.
- **Copy all as spreadsheet** uses the same split, with only the name, date, time in, time out, and hours columns.

### Who can see what
- An `is_admin` flag on each person's profile decides who sees the admin view.
- Supabase row-level security enforces this in the database. Staff can read and save only their own hours. Admins can read everyone's.
- Creating and deleting logins needs Supabase's **service role key**. That key stays on the server in `api/users.js`, a Vercel serverless function. The function checks that the caller is an admin before it does anything.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | HTML, CSS, and JavaScript in one file. No framework, no build step. |
| Database and sign-in | Supabase (PostgreSQL and Auth), loaded from a CDN |
| User management API | Vercel serverless function (`api/users.js`) |
| Excel export | SheetJS (`xlsx`), loaded from a CDN |
| Hosting | Vercel |

## Setup

### 1. Create the database

In your Supabase project, open the **SQL Editor** and run:

```sql
-- Each person's name, employee ID and admin status
create table if not exists public.profiles (
  id          uuid primary key references auth.users (id) on delete cascade,
  name        text,
  last_name   text not null default '',
  employee_id text unique,
  is_admin    boolean not null default false
);

-- One row per person per week
create table if not exists public.weekly_hours (
  user_id    uuid not null references auth.users (id) on delete cascade,
  name       text,
  week_start date not null,
  selections text[] not null default '{}',
  updated_at timestamptz not null default now(),
  primary key (user_id, week_start)
);

-- People an admin has allowed to edit a locked past week
create table if not exists public.week_unlocks (
  user_id    uuid not null references auth.users (id) on delete cascade,
  week_start date not null,
  primary key (user_id, week_start)
);

-- Checks whether the signed-in user is an admin
create or replace function public.is_admin()
returns boolean language sql stable security definer set search_path = public as $$
  select coalesce((select is_admin from public.profiles where id = auth.uid()), false)
$$;

alter table public.profiles     enable row level security;
alter table public.weekly_hours enable row level security;
alter table public.week_unlocks enable row level security;

-- People see their own profile; admins see everyone's
create policy "read own profile or admin" on public.profiles
  for select to authenticated using (id = auth.uid() or public.is_admin());

-- People see and save only their own hours; admins can see everyone's
create policy "read own hours or admin" on public.weekly_hours
  for select to authenticated using (user_id = auth.uid() or public.is_admin());
create policy "add own hours" on public.weekly_hours
  for insert to authenticated with check (user_id = auth.uid());
create policy "update own hours" on public.weekly_hours
  for update to authenticated using (user_id = auth.uid()) with check (user_id = auth.uid());

-- People see their own unlocks; only admins add or remove them
create policy "read own unlocks or admin" on public.week_unlocks
  for select to authenticated using (user_id = auth.uid() or public.is_admin());
create policy "admins add unlocks" on public.week_unlocks
  for insert to authenticated with check (public.is_admin());
create policy "admins remove unlocks" on public.week_unlocks
  for delete to authenticated using (public.is_admin());
```

> **Note:** these policies let any signed-in user save their own hours for any week. The app hides the Save button on locked weeks, but the database does not check the lock.

### 2. Create the first admin

The **Users** screen can only be opened by an admin, so the first admin is created by hand:

1. In Supabase, go to **Authentication > Users > Add user**. Enter an email and password and tick **Auto confirm**.
2. Copy the new user's ID.
3. In the SQL Editor, run:

   ```sql
   insert into public.profiles (id, name, last_name, employee_id, is_admin)
   values ('<user id>', 'First', 'Last', '1001', true);
   ```

After that, sign in as this admin and add everyone else from the **Users** button.

### 3. Connect the app

Open `config.js` and paste in your Supabase **Project URL** and **anon (publishable) key**. Find them in Supabase under **Project Settings > Data API** and **Project Settings > API Keys**.

The anon key is meant to be public. The row-level security rules above are what protect the data.

### 4. Run it locally

There is nothing to install. Serve the folder with any static server:

```bash
npx serve .
```

Staff hour entry and the admin hours view work this way. The **Users** screen calls `/api/users`, which only runs on Vercel. To test it locally, use the Vercel CLI instead:

```bash
npx vercel dev
```

## Deploying

1. Import the repository into [Vercel](https://vercel.com). No build settings are needed.
2. In **Project > Settings > Environment Variables**, add:

   | Name | Value |
   | --- | --- |
   | `SUPABASE_URL` | The same Project URL as in `config.js` |
   | `SUPABASE_SERVICE_ROLE_KEY` | Supabase **Project Settings > API Keys > service_role** |

3. Redeploy so the function picks up the variables.

> **Warning:** the service role key bypasses all row-level security. Never put it in `config.js` or any file the browser loads. Keep it only in Vercel's environment variables.

### `/api/users` reference

Every request needs `Authorization: Bearer <Supabase access token>` from a signed-in admin. Other callers get `403`.

| Method | Body or query | What it does |
| --- | --- | --- |
| `GET` | | Lists all users with email, name, last name, employee ID and admin flag |
| `POST` | `{ name, last_name, employee_id, email, password }` | Creates a login and profile. If the profile fails (for example a duplicate employee ID), the login is removed again. |
| `PATCH` | `{ id, name, last_name, employee_id, email, password }` | Updates a user. A blank `password` keeps the current one. |
| `DELETE` | `?id=<user id>` | Deletes the login and, through the cascade, its profile, hours and unlocks. Admins cannot delete themselves. |

## Project structure

```
index.html     The whole app: layout, styles and logic
config.js      Your Supabase URL and anon key
api/users.js   Vercel function that lets admins manage users
docs/          README screenshots
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The **Users** screen says "Server is missing SUPABASE_URL or SUPABASE_SERVICE_ROLE_KEY." | Add both environment variables in Vercel and redeploy. |
| The **Users** screen says "Only admins can manage users." | Set `is_admin = true` on that person's row in `profiles`. |
| Someone signs in but sees their email instead of their name | They have a login but no row in `profiles`. Edit them in **Users** and save, or add the row in SQL. |
| "That employee ID is already in use." | Employee IDs must be unique. Pick another or edit the existing user. |
| A staff member can't save last week's hours | The week locked on Monday at 11:59 PM. As an admin, open that week and use **Allow edits**. |
