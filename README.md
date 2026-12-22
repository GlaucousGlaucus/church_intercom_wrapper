# Church Media Intercom

A single-page join form for a Church Media team intercom. Volunteers enter their name, pick a role and type the room password. The page then opens [Comms.cam](https://comms.cam/), the browser intercom built on [VDO.Ninja](https://vdo.ninja/), with the right room and groups already set.

It is one static HTML file with no dependencies, build step or backend.

## Features

- Role presets, so nobody has to configure groups by hand
- Role-specific instructions shown before joining
- Optional "remember me" for name and role (never the password)
- Mobile-friendly, with keyboard focus styles and screen reader labels

## Roles

| Role | Groups available | Listening on join |
| --- | --- | --- |
| Camera personnel | 1 | 1 |
| Video Director | 1–6 | 1–6 |
| Lyrics Operator | 1–6 | 1–6 |
| Other | 6 | 6 |

Group 1 is for cameras, Group 2 for the Video Director, Group 3 for Lyrics and Group 6 for Other. Groups 4 and 5 are unassigned.

## Usage

1. Connect your headset and open the page.
2. Enter your name, choose your role and type the room password from your team leader.
3. Select **Join intercom**.
4. In Comms.cam, allow microphone access and tap **START**.
5. Tap a group button to talk there. Tap it again to leave.

Comms.cam can restore earlier group selections, so check the active buttons each time you join.

## Running locally

Save the page as `index.html`, then run:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

## Configuration

Edit these constants in the `<script>` block of `index.html`:

| Constant | Purpose |
| --- | --- |
| `ROOM` | Comms.cam room name |
| `ROLES` | Groups, default listening groups and instructions for each role |
| `STORAGE` | `localStorage` key for the remembered name and role |

Each role looks like this:

```js
camera: {
  groups: '1',   // groups the user can access
  listen: '1',   // groups they hear on join
  text: 'Instructions shown before joining.'
}
```

When adding or renaming a role, also update the matching radio button, whose `value` must equal the key in `ROLES`. If you change the room name or groups, update the text in the page as well.

## How it works

On submit, the page builds a Comms.cam URL and redirects to it:

| Parameter | Value |
| --- | --- |
| `room` | `ROOM` |
| `label` | The user's name |
| `groups` | The role's available groups |
| `groupview` | The role's listening groups |
| `password` | The password the user typed |

## Security

- The password is passed in the Comms.cam URL. It can appear in browser history, so do not share or screen-share that URL after joining.
- This page never stores the password, but Comms.cam saves the room name and password in the browser so it can offer to rejoin. On shared devices, clear site data for `comms.cam` or use a private window.
- Use only letters and numbers in the password. Comms.cam adds it to VDO.Ninja links without URL-encoding it, so characters such as `&` and `#` may break them.
- Roles are a convenience, not access control. Anyone with the password can edit the URL to reach other groups.

## Credits

Built on [VDO.Ninja](https://vdo.ninja/) by Steve Seguin, through its [Comms](https://docs.vdo.ninja/steves-helper-apps/comms) intercom app at [Comms.cam](https://comms.cam/). VDO.Ninja handles all of the audio. This page only builds the join link and contains no VDO.Ninja code.

VDO.Ninja source and license: [steveseguin/vdo.ninja](https://github.com/steveseguin/vdo.ninja). This project is not affiliated with or endorsed by VDO.Ninja.
