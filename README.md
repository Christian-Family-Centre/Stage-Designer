# Stage Designer — CFC Production

Lay out lights and LED panels on CFC's stages (Auditorium, Shed) in 2D. It checks for over-allocated stock, DMX address clashes and truss loads.

- Front end: `index.html` (one static file, served by GitHub Pages).
- Back end: Supabase project `cfc-timesheets`, schema `stage`. All access goes through the `public.stage_api` RPC.
- Login: the crew's timesheet link and PIN. Access is managed in `stage.members`.

Coordinates are in metres. x runs left (−) to right (+) as seen from the audience, y runs upstage (+), and z is height above the room floor.

Rotation: `rotation_deg` is the turn seen from above, `tilt_deg` pitches the face down or up, and `roll_deg` spins a fixture on the spot as seen front-on.

LED pixels: each panel type carries `px_w` × `px_h` (set on the Stock page). Panels touching edge to edge count as one screen, and etherCON runs give the pixels on each data run.

Audio stock take: audio gear lives in `stage.fixture_types` with an `audio_*` category (desk, stage box, amp, PA speaker, monitoring, IEM, wireless, wired mic, DI / interface, backline, stand, cable, other). It shows on the Stock page under the Audio tab, is never placed on a layout, and crew can add new gear types there (`stage_stock` action `type_add`). Seeded Dec 2026 from the Patch Lists sheet and the hire Technical Specifications (rev 1-2025); items where the two disagree carry a note to confirm.

Patch list: each layout has its own audio patch (`stage.patch_lines`, loaded by `layout_get` and saved by `layout_save` under `patch`). Open **Patch** in the header. Each row reads in signal order — source → mic/DI (+48V) → stand → stage socket → stagebox input → desk channel — and is coloured by stagebox. Sort by desk, by stagebox or by stage position; tick lines off at line check; print a patch sheet; copy a patch from another layout. Inputs show on the top view as numbered dots (outputs as squares) that you can drag; tap one to see its full path to the desk, and use Remove from map (or Delete) to take a dot off the map without removing the line; ⊘ in the table does the same. Warnings flag a doubled-up desk channel or socket, and more of a mic/DI than is in service.
