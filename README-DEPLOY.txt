FIRDAWS ISLAMIC CENTRE - SECURE ROLE UPDATE

FINAL PERMISSIONS
- Admin: view, create, edit, and delete every teacher's report; manage teacher accounts; view teacher names and login codes.
- Teacher: create reports and view/edit/delete only reports owned by their own authenticated account; cannot list other users or read login codes.
- The database policies are the security boundary. Hiding buttons in the website is not sufficient by itself.

PACKAGE CONTENTS
- index.html: updated frontend while retaining the existing site design and report workflows.
- apple-touch-icon.png: app icon.
- supabase/migrations/20261217_firdaws_role_security.sql: RLS policies and admin-only RPC for profile/login-code listing.
- supabase/functions/manage-teacher-account/index.ts: admin-only teacher account management.
- supabase/functions/resolve-login-code/index.ts: login-code sign-in resolver; returns only an authenticated session.

DEPLOYMENT ORDER
1. Back up the Supabase database.
2. Review the SQL migration carefully, then run it in Supabase SQL Editor. It replaces existing policies on user_profiles and student_reports. It will stop if duplicate login codes (case-insensitive) exist.
3. Deploy the two Edge Functions from their included folders:
   - manage-teacher-account
   - resolve-login-code
4. Confirm these Edge Function secrets are configured: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY. Never put the service-role key in frontend code.
5. Publish index.html and apple-touch-icon.png to the website.
6. Test using one admin and two teacher accounts before general use.

IMPORTANT DATA CHECKS BEFORE ENABLING RLS
- This migration assumes public.user_profiles has id (UUID), display_name, login_code, role; and public.student_reports has id, report_data, updated_at, created_by (UUID).
- Verify that every existing report has the correct created_by UUID. A report with NULL or incorrect created_by will not be visible/editable to a teacher. Admin can still see/manage all reports after the migration.
- Confirm role value for the administrator is exactly 'admin' and teacher role is exactly 'teacher'.
- If the app has additional tables containing private user data, review their RLS separately.
- Configure rate limiting / abuse protection for resolve-login-code to reduce login-code guessing.
- Local browser storage is not protected by Supabase RLS. Use individual browser/device profiles where possible and always sign out on shared devices.

POST-DEPLOYMENT TEST
A. Sign in as Teacher A: only A's reports should appear; A can create/edit/delete A's reports.
B. Sign in as Teacher B: B must not see or alter A's reports, even through direct Supabase requests.
C. Sign in as Admin: admin can see, edit, and delete reports from both A and B; admin can manage teacher accounts and view login codes.
D. Verify PDF/print and existing backup/import workflows after deployment.

This package is prepared for deployment; it does not make changes to the live Supabase project or GitHub Pages automatically.
