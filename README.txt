OUR FAMILY 2.0 — ANDROID / ACODE PROJECT

FILES
- index.html       Website frontend (existing dark navy / purple / blue design retained)
- setup.sql        Additive Supabase setup for the features used by this version
- assets/logo.png Your Our Family 2.0 logo

IMPORTANT DATA SAFETY
- The SQL is designed to add missing tables/columns and policies without dropping tables or deleting rows.
- It preserves existing records. Still, take a Supabase backup before running SQL.
- Existing policies are not dropped. If old policies conflict with this app, inspect them before making changes.
- Never put a Supabase service_role / secret key in index.html. The included key is the public publishable key supplied in the project chat.

FIRST-TIME SETUP
1. Extract this ZIP into a folder on your phone.
2. Open the extracted folder in Acode. Keep assets/logo.png in the assets folder.
3. In Supabase Dashboard, open SQL Editor > New query. Review setup.sql, then run it.
4. In SQL Editor, run the verification query shown at the bottom of setup.sql. It should show your email with role=admin and status=active.
5. Open Storage and confirm the private bucket named family-media exists. The SQL creates it only if it was missing.
6. In Authentication > URL Configuration, set the Site URL and Redirect URLs to your deployed HTTPS site URL.
7. Test with your admin account, then with a separate invited member account before sharing the site.

INVITING A FAMILY MEMBER
1. Member submits Request access on the site.
2. Admin approves the request in Admin > Pending access requests.
3. Admin creates the approved email in Supabase Authentication > Users > Add user.
4. The setup trigger activates accounts whose email has an approved_invites record. Do not manually set a member to active unless you have verified the request.

PUBLISHING
Upload the project folder contents to a static host such as Cloudflare Pages or Netlify. Preserve the assets folder structure so assets/logo.png resolves.

CALLS
The included calling feature uses browser WebRTC and Google's public STUN server only. Calls can fail on some mobile networks or restrictive NATs; TURN is not included in this best-effort version. Use HTTPS and allow microphone/camera permissions.

SECURITY NOTES
- Use a unique password for your Supabase account and never share it.
- Keep public sign-ups disabled in Supabase Auth if your family workflow is invitation-only.
- The browser contains only the public publishable key. Never paste a service_role or secret key into the website.
- Review Supabase RLS policies after running setup.sql, especially if the project already had older policies.
- The website is a static frontend; Supabase enforces access through database/storage policies.
