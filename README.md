# Stage Designer — CFC Production

Lay out lights and LED panels on CFC's stages (Auditorium, Shed) in 2D. It checks for over-allocated stock, DMX address clashes and truss loads.

- Front end: `index.html` (one static file, served by GitHub Pages).
- Back end: Supabase project `cfc-timesheets`, schema `stage`. All access goes through the `public.stage_api` RPC.
- Login: the crew's timesheet link and PIN. Access is managed in `stage.members`.

Coordinates are in metres. x runs left (−) to right (+) as seen from the audience, y runs upstage (+), and z is height above the room floor.

Rotation: `rotation_deg` is the turn seen from above, `tilt_deg` pitches the face down or up, and `roll_deg` spins a fixture on the spot as seen front-on.

LED pixels: each panel type carries `px_w` × `px_h` (set on the Stock page). Panels touching edge to edge count as one screen, and etherCON runs give the pixels on each data run.
