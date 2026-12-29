# HUNAR

**Pehchaan Aapki — Hunar Aapka**

Responsive employee profile and employer directory web app.

## Features
- Employee and employer sign-up / login with Supabase Auth
- Employee profile and employer company profile
- Employer-only directory of completed employee profiles
- Search and filters for skills and experience
- Employee details include education, location, work city and current in-hand salary
- Private Supabase Storage bucket integration for attachments (10 MB limit)
- Mobile-friendly black and cyan interface

## Setup
1. Open `index.html` in a local web server or deploy the repository with GitHub Pages.
2. The Supabase project URL and publishable key are configured in the frontend. Publishable keys are intended for browser use; never put a Supabase secret/service-role key in client code.
3. Configure Supabase Auth email confirmation and redirect URLs for the deployed domain.
4. Confirm the `profiles` table policies allow users to read/update their own profile and allow authenticated employers to read only completed employee profiles.
5. Create/keep the private Storage bucket named `hunar-files` with a 10 MB limit and authenticated per-user folder policies.

## Security
- Do not commit secret keys, service-role keys, passwords, or private tokens.
- The browser app uses the Supabase publishable key; database RLS is the security boundary.
- Review the GitHub Actions security workflow results after each push.

## Important
This repository contains the frontend. Supabase Auth, database, RLS and Storage remain hosted in the linked Supabase project. Verify email redirects and Storage policies before production use.
