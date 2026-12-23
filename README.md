<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/eccm-reveal.webp">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/eccm-dark.png">
    <img src="./assets/eccm-light.png" alt="ECCM Workspace" width="420">
  </picture>
</h1>

**One shared liturgy for everyone preparing Sunday worship at ECC Manila.**

[Open the live workspace](https://eccm-workspace.vercel.app/) · Sign-in required for ministry teams

When a song changes during planning, the music team needs the new chords, the bulletin editor needs the right title and credits, and the church needs an accurate record of when it was sung. Keeping separate copies of those details makes it easy to miss an update.

ECCM Workspace connects the documents the church already uses around one service date. The team agrees on the order of worship once, then carries those decisions into the schedule, rehearsal materials, and bulletin.

> **Ministry stays in people’s hands.** ECCM Workspace has no AI integration. Pastors and ministry volunteers choose the readings, select the songs, assign responsibilities, and review what the congregation receives. The software handles the repeated copying and recordkeeping.

## Planning together in real time

During Monday’s planning meeting, one person can enter the Scripture reading while another selects a hymn and a third confirms who will lead the service. **All three work on the same Sunday draft at the same time.**

- **Presence** shows who is online and which field each person is editing.
- **Save status** distinguishes confirmed changes from edits still waiting to sync.
- **Conflict resolution** lets a planner choose *Keep mine* or *Use theirs* if two people change the same field. The team resolves conflicts before finalizing.

## What happens when a song changes?

```mermaid
flowchart TD
    A["Church SongList"] -->|Select a hymn| B["Shared Sunday draft"]
    C["Readings and assignments"] --> B
    B -->|Team reviews and finalizes| D["Saved liturgy"]
    D --> E["Worship set and chord links"]
    D --> F["Bulletin content"]
    D --> G["Song history and service schedule"]
    F -->|Editor reviews| H["Print and digital editions"]
```

While the team is still deciding, draft edits stay out of the schedule. **Finalizing the liturgy** triggers updates to the selected songs’ *Last Sung* dates and the corresponding fields in the service planning workbook. Worship Planning reads the saved song order, and the bulletin draws in titles, credits, readings, and assignments.

The bulletin editor can adjust wording or layout without changing the approved liturgy. Publishing remains a separate step. The team can generate the website cover from the next locked service and upload the complete PDF for the printed QR code. Both links stay the same from week to week.

## Inside the workspace

| Module | What the team can do |
| --- | --- |
| **Service Review** | Revisit the previous Sunday’s liturgy alongside meeting minutes and look up earlier reviews. |
| **Liturgy Planning** | Start from a date-based template for a regular service, Communion, Congregational Prayer and Praise, or a creed reading. Prepare the order of worship and export a poster. |
| **Worship Planning** | Follow the saved song order, open chord sheets and listening links, and coordinate musicians and backup singers. |
| **Study Area** | Open a passage from the plan, switch translations, and keep study notes and annotations. |
| **Bulletin** | Edit the linked content, preview reading spreads, and arrange pages for printing. |
| **Miscellaneous · Bulletin Publishing** | Update the website cover and the digital bulletin behind the congregation’s QR code. |
| **Kids Ministry** *(in development)* | Coordinate Sunday School lessons, teachers, assistants, and refreshments with the existing schedule. |
| **Resources** | Find shared spreadsheets and meeting links in one place. |
| **Admin Console** | Manage planner profiles and check connections to the services the workspace depends on. |

Shared reminders keep follow-up tasks visible between planning meetings.

## How the systems work together

The service date connects each draft and finalized liturgy to the right week in the church’s records. Each source keeps a distinct role.

| Technology | Role in ECCM Workspace |
| --- | --- |
| **React, TypeScript, and Vite** | Provide the browser interface for planning, study, document previews, and exports. |
| **Vercel** | Hosts the web app and runs backend API functions that check access before calling external services. |
| **Supabase Auth and PostgreSQL** | Authenticate planners and store drafts, finalized liturgies, reminders, and review records under row-level access policies. |
| **Supabase Realtime** | Shares editor presence and delivers confirmed field changes to other planners working on the same date. |
| **Google Sheets API** | Reads the song library and ministry schedules. Writes song history and designated service details back to the relevant sheets. |
| **Google Drive API** | Connects chord files and updates published bulletin files while preserving their existing links. |
| **ESV API and API.Bible** | Retrieve Scripture passages for planning and study in the selected translation. |

## Thinking about a workspace for your church?

Which details does your team copy from one document to another every week? I’d be glad to hear how your church prepares for Sunday and explore what a workspace built around your ministry could look like.

**Jervil Angelo D. De Leon** · [jervilangelo.online](https://jervilangelo.online/) · [deleonangelojervil@gmail.com](mailto:deleonangelojervil@gmail.com)

---

*This public repository showcases ECCM Workspace. The application is proprietary and access is reserved for authorized ministry teams.*
