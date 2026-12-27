# Kids Roster

A classroom iPad app for First Church kids ministry. It shows who is in the room, handles pickup, and gives the check-in desk and classrooms a way to talk.

**Status:** clickable prototype. Kids and rooms are made up, voice is simulated, and nothing is connected to Planning Center (PCO) yet.

## Try it

Open `prototype/index.html` in a browser. The controls under the screen pretend to be the check-in desk.

## Decisions so far

### Classroom screen

Everything stays on one screen, with no flipping between pages.

- **Top strip:** date, time and current service on the left, notifications in the middle, speak button on the right.
- **Left side:** kids in the room.
- **Right side:** checking out.

### Pickup

1. Families check in through PCO.
2. The check-in desk taps **Send out** when a parent arrives, and the classroom is notified.
3. The classroom taps **Sent**. That is the check-out. There is no extra step at the desk.
4. Rooms with pickup at the door use the same **Sent** button without the desk.
5. If a child has not reached the desk, the desk taps **Not here yet** and the room is alerted. After 30 seconds with no answer, all rooms are alerted.

Check-out is recorded in this app only. PCO's Check-Ins API is read-only, so PCO will not show kids as checked out.

### Voice

- One button: hold to speak, double tap to stay on, tap once to mute.
- People can still hear others while they speak.
- A dropdown picks all rooms, the check-in desk or one room.
- A mic left on turns off after 30 seconds, and the check-in desk can mute any room.

### Schedule

- Sundays: 8:30, 10:30 and 12:30 services
- Some Wednesday nights: Bible study with kids
- Occasional special events

## Planned

- Check-in desk screen
- Live roster from PCO, checked by one server every few seconds
- Real voice between iPads
- Personal logins and a record of every check-out
- Security tags as a second way to approve pickup

## Open questions

- When the screen should switch from one service to the next
- Whether the desk uses the same split layout
- Whether sound plays reliably in a web app on iPads, or a native iPad app is needed

## Keep out of this repo

Never commit PCO keys, passwords, or real information about children or families, even while the repo is private.
