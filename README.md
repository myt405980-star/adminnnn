# Queen Store Admin

This repository contains the standalone Queen Store administration dashboard.

## Publish with GitHub Pages
- Upload the contents of this ZIP to the repository root.
- In Settings → Pages, select Deploy from a branch, `main`, and `/ (root)`.
- Open the Pages URL to reach the admin login.

The dashboard uses the existing Supabase project. Keep the Supabase publishable key client-side only; never add a service-role or secret key.

The admin dashboard still requires Supabase authentication and the existing admin role/policies. A separate URL does not replace access control.
