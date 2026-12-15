# CS 230: Operating Platforms

## The Gaming Room – Draw It or Lose It Software Design Document

This repository contains the software design document I created for The Gaming Room, covering the requirements, design constraints, domain model, platform evaluation, and final recommendations for their game, Draw It or Lose It.

---

## Reflection

### Who was the client, and what type of software did they want designed?

The client was The Gaming Room, a company with a game called Draw It or Lose It that was only available as an Android app. In the game, teams compete to guess a puzzle from stock drawings over four one-minute rounds. The Gaming Room wanted to expand it into a web-based game that could run on many platforms. Their requirements were that a game could have one or more teams, each team could have multiple players, game and team names had to be unique, and only one instance of the game service could exist in memory at a time.

### What did I do particularly well in developing this documentation?

I think my strongest work was connecting every technical decision back to what the client actually asked for. In the Domain Model, I didn't just list the object-oriented principles. I explained how each one met a requirement, like how encapsulation with no setter methods protects the unique ids and names. In the Evaluation section, I compared Mac, Linux, Windows, and mobile platforms with real details like licensing costs, which made my final recommendation of Linux on a cloud provider easy to back up.

### What about working through a design document was helpful when developing the code?

Writing out the design constraints first made the code decisions obvious. Once I wrote down that only one copy of the game data could exist and that many players would connect at the same time, it was clear why GameService needed the singleton pattern and a synchronized getInstance() method. Planning the unique name requirement ahead of time also led directly to using the iterator pattern to check existing names before adding new ones. The document gave me a plan, so I wasn't figuring things out while coding.

### If I could revise one part of my work, what would I pick, and how would I improve it?

I would revise the System Architecture View, which was optional and left without detail. My Recommendations section describes a full setup with a load balancer, several Linux servers in Docker containers, a PostgreSQL database, and a CDN, but it's all explained in text. I'd add a diagram showing how those pieces connect, so the client and the development team could understand the whole system at a glance.

### How did I interpret the user's needs and implement them in my design? Why is it important to consider the user's needs?

I treated each of the client's requirements as something the design had to prove it could handle. For example, players need to play from any device, so I recommended a Linux back end that serves the game through standard web technologies any browser can use. Players also need games to feel fair and in sync, so I recommended keeping the official game timer on the server. Considering the user's needs matters because software that works technically but doesn't fit how people actually use it isn't successful. The users are the reason the software exists.

### How did I approach designing software, and what would I use in the future?

I started by understanding the requirements and constraints before thinking about code, then modeled the system with a UML class diagram, and finally evaluated platforms against what the client needed. In the future, I would keep using UML diagrams to plan class relationships, design patterns like singleton and iterator to solve common problems, and side-by-side comparisons when choosing platforms or tools. I would also add architecture diagrams earlier in the process and check my design with the client at each stage so changes are caught early.
