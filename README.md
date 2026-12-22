# ATHLETE platform
A responsive training tracker with Supabase authentication and per-user cloud data.

## Setup
1. Create a Supabase project.
2. In Supabase SQL Editor, run all of `schema.sql`.
3. In Supabase Project Settings > API, copy the Project URL and anon/public key.
4. Edit `index.html` and replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY`.
   Never put a service_role key or database password in browser code.
5. In Supabase Authentication URL Configuration, set Site URL to your GitHub Pages URL and add that URL to Redirect URLs.
6. In GitHub repository Settings > Pages, deploy from branch `main`, folder `/ (root)`.

The site uses Supabase Row Level Security so each signed-in user can access only their own profile and logs.
