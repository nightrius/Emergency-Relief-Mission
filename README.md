# Emergency Relief Mission (E.R.M.)

A 2D serious game about humanitarian logistics, built in Unity (C#). Players procure resources and deliver them to disaster-hit areas.

Watch the trailer: https://www.youtube.com/watch?v=BhUZyb8iaCQ

> **Note on source code:** This project was built during an internship at The Logistics Institute – Asia Pacific (TLI-AP) and is covered by a non-disclosure agreement (NDA). The project files and source code cannot be shared, so this repository contains only a description of my work and the public trailer.

## My role

I owned the **Unity user interface (UI) layout and map system**, and developed core gameplay mechanics and systems in C#.

- Built the UI layout and the map where players see affected areas and plan deliveries
- Connected the UI directly to the simulation state, so every delivery appears on screen immediately
- Handled 10+ affected areas and 10+ resource types, giving the player instant feedback
- Worked in an Agile workflow with 3 other interns, using Git, GitHub and Trello to track bugs and share code

## Result

A serious game for learning, delivered within a 5-month internship (Sep 2022 to Jan 2023).

## Tech

- Engine: Unity3D
- Language: C#
- Tools: Unity UI, Git, GitHub, Trello
- Team: Team of 3 interns
- Duration: 5 months (Sep 2022 to Jan 2023)
- Client: The Logistics Institute – Asia Pacific (TLI-AP)

## Case study

**Problem.** In a logistics simulation, the player has to know the state of every delivery at a glance. If the screen lags behind the simulation, the player makes decisions on old information.

**Constraint.** A 5-month internship with a team of 3, a Unity project, and the game had to be usable as a learning tool.

**What I tested.** I tested the UI by triggering many deliveries at once and compared the screen against the simulation state

**What failed.** The UI showing out-of-date numbers, or the map getting crowded with 10+ areas.

**What I changed.** I connected the UI directly to the simulation state instead of updating it separately.

**What happened.** Every delivery appears on screen immediately, across 10+ affected areas and 10+ resource types.

## What I would do next

- Add RestAPIs to connect the data to a live databse for easier tracking of data
