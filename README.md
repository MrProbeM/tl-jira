# TL Jira — Project Management System

A project management system built for **Truck Lagbe's** product and engineering teams, replicating the real boards the teams run on: a Kanban board for product (PRD) and a Scrum board for development (TD), with shared data across the team.

**Live:** https://yeasinahammed.com/jira/

## What it does

- **Two boards, two workflows**
  - PRD (Kanban): To Do, In Progress, In Design, Ready for Brief, In Development, Done, with an Expedite lane for Highest-priority issues
  - TD (Scrum): To Do, In Progress, In Code Review, Ready for QA, In QA, Done, grouped by sub-task
- **Issues**: Bug, Epic, Story, Sub-task, Task; priorities Highest to Lowest; create, edit, drag and drop between columns
- **Sprints**: create, choose, edit, start, and complete sprints with goals
- **Backlog** with sprint planning
- **JQL-style search** across issues
- **Dashboard and reports** for team visibility
- **Automation rules** and **settings**, including member management
- **Roles**: board-level administration (the product owner is Admin on PRD, member on TD, matching the real setup)

## How it is built

- `index.html`: the live version. Single-file app with Google sign-in and shared data in Firebase Firestore (issues, sprints, and activity in dedicated collections; team-only security rules: signed-in read, member-only write, owner-only member list). Verified end to end: an issue created by one member persists across reloads and is visible to the team.
- `tl-jira-static.html`: the earlier static prototype with browser-session data and an "Acting as" member switch, kept for reference.

Known limits, stated plainly: automation rule toggles are local only, and two people creating issues at the exact same moment could clash on the issue-number counter.

## Why build it

The teams needed their exact workflow (columns, sprint cadence, roles) in a tool they control, without per-seat licensing friction for a growing team. TL Jira copies the structure faithfully, then makes it shareable with a link and a Google sign-in.

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) · [LinkedIn](https://www.linkedin.com/in/yeasin-ahammed)
