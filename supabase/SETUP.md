# CineDuniya backend setup

This repository now includes a Supabase schema starter. It is **not live until a Supabase project is connected and configured**.

## 1. Create the backend
1. Create a Supabase project at https://supabase.com/dashboard.
2. Open **SQL Editor** in that project.
3. Run the complete contents of `schema.sql`.
4. In **Project Settings → API**, copy the Project URL and the publishable/anon key. Never use or expose the service-role key in browser code.

## 2. Configure the website
1. Open `assets/js/supabase-config.js`.
2. Replace the two placeholder values with your Project URL and publishable/anon key.
3. Commit the file to GitHub and redeploy the website.

The publishable/anon key is designed for browser use only when Row Level Security (RLS) is enabled. Never put the service-role key in this repository.

## 3. Create your Owner account
1. Open the deployed `/auth.html` page and sign up using your own email.
2. Verify your email if Supabase asks.
3. In Supabase SQL Editor, run this one-time statement, replacing the example email with the exact email you registered:

```sql
update public.profiles
set role = 'owner'
where id = (
  select id from auth.users
  where lower(email) = lower('YOUR-OWNER-EMAIL')
);
```

4. Sign in again. The dashboard should identify your account as Owner.

Do not promote anyone else to Owner. A partner should be assigned the Partner role by the Owner after a written agreement.

## 4. Assign a Partner role
After the person has created and verified their own account, the Owner can assign Partner access from the Supabase SQL Editor. Replace the email with the partner's exact verified email:

```sql
update public.profiles
set role = 'partner'
where id = (
  select id from auth.users
  where lower(email) = lower('PARTNER-EMAIL')
);
```

To remove Partner access, change `partner` back to `user`. Never share your Owner password with a partner.

## 5. Important security and content rules
- The browser must never contain the Supabase service-role key.
- RLS policies protect profiles, movie records and storage.
- Partner uploads enter as **pending** and unpublished. Only the Owner can approve rights and publish.
- Upload only content you own, public-domain content whose status is verified for the target country, or content covered by a written licence.
- A storage bucket is private. Public playback needs a later server-controlled signed-URL flow and rights review; do not expose private files with permanent public links.
- Do not share passwords, OTPs, recovery codes or secret keys in chat.

## Current status
The schema and starter pages are committed as source files only. No Supabase project has been created or connected by this repository change, and the existing public website is not yet upgraded until deployment succeeds.
