# PANTHER LOUD SYSTEM — starter UI

This is a mobile-friendly frontend prototype only. It is not connected to Discord and does not contain a working login, database, audio engine, or hosting configuration.

## Included in this starter
- Dashboard layout for Owner/Admin/Reseller/User concepts
- Two separate official application-bot slots
- Audio URL and MP3/MP4 upload interface
- Playback, queue, loop, shuffle, individual and master controls
- Volume and EQ controls
- Access-key management interface placeholder

## Important
- No self-bot support or personal Discord user-token fields. Discord prohibits automating normal user accounts.
- Never paste bot tokens into browser code or public website forms. Configure official bot tokens as server-side secrets/environment variables.
- 200% is a UI gain ceiling, not a promise of louder physical output. Add a limiter; extreme gain clips audio and can damage hearing.
- YouTube playback/downloading must respect YouTube terms and copyright. Backend source support must be chosen accordingly.

## Next implementation stage
Connect this UI to a backend with secure key authentication, database-backed roles/keys, secret storage, upload processing, and a persistent voice/audio worker. A normal static website host cannot keep Discord voice bots connected 24/7.

## Key permissions decision
- OWNER: full control; can issue and revoke Admin/User keys.
- ADMIN: can issue and revoke User keys only; cannot create Admin or Owner keys.
- USER: dashboard access only, limited by assigned permissions.
These permissions are design requirements and are not yet enforced by a backend.
