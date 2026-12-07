# Project memory

## Product intent & audience

- App downloaded from GitHub (hic7am9/41): apartment/property management and reservations app (تطبيق إدارة الشقق والحجوزات).
- Audience: users managing apartments and bookings (hosts/managers), likely Arabic-speaking.

## Brand personality & voice

- User communicates in Arabic; UI and responses should be Arabic-first.

## Visual design & UX direction

- Existing codebase defines the design; avoid redesigning unless requested. Preserve current structure when editing.

## Decisions, constraints & rationale

- Fixed five pre-existing TypeScript build errors (one in invite-link flow during registration, rest in backup/restore page); build now passes.
- Deployed three updated edge functions: iCal calendar export, email invitations, calendar sync.
- Project is fully set up and running locally; editable on request.

## Open questions & assumptions

- Backend setup details (Supabase?) not yet confirmed; database instruction files were loaded during edge function deployment.
- Deployment target and hosting environment for the app itself unknown.
- Any further customization desired by user is undefined beyond "ready for edits".