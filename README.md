# CineDuniya

CineDuniya is a movie and video discovery project. Streaming and downloads must use content that is owned, public domain in the target territory, Creative Commons with compatible terms, or covered by written licences.

## Backend starter added
- `auth.html`: Supabase sign-in, sign-up and password reset starter.
- `dashboard.html`: role-aware Owner/Partner dashboard starter and private video upload.
- `assets/js/supabase-config.js`: browser-safe Supabase configuration placeholders.
- `supabase/schema.sql`: database tables, Row Level Security policies and private storage bucket.
- `supabase/SETUP.md`: setup, Owner bootstrap and Partner role instructions.

## Setup
Follow [Supabase setup instructions](supabase/SETUP.md). The backend is not active until a Supabase project is created, the SQL is run, the browser config is set, and the site is redeployed.

Never commit a Supabase service-role key or share passwords/OTP codes. The browser may use only the publishable/anon key with RLS enabled.

## Current limitations
- No Supabase project is connected yet.
- No native Android APK/AAB build is included in this repository change.
- Uploaded media is private and pending review; public playback needs a secure signed-URL delivery flow and verified content rights.
- Partner role assignment is controlled by the Owner.
