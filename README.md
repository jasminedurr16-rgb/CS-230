# CS 230 Operating Platforms - Draw It or Lose It

## Project Summary
The client was The Gaming Room, a company that had a game called Draw It or Lose It that only ran on Android. They wanted to turn it into a web-based game that could run on many platforms, like Windows, Mac, Linux, and mobile devices. The game needed to support multiple teams with multiple players, and every game and team name had to be unique. Only one instance of the game service could exist in memory at a time.

## What I Did Well
I think I did well on the Evaluation table. I compared Mac, Linux, Windows, and mobile devices for the server side, client side, and development tools, and I kept it focused on what actually mattered for the client, like cost and how easy it would be to scale.

## How the Design Document Helped With the Code
Working through the design document helped me understand why the code was set up the way it was. For example, the singleton pattern made more sense once I understood the requirement that only one game service could exist at a time. Writing out the requirements first made the code easier to follow.

## What I Would Revise
I would go back and improve the Recommendations section. I would add more detail about how the game would handle outages and reconnecting players, and I would add a diagram of how the clients, server, and database connect.

## Interpreting the User's Needs
I focused on what the client and their players actually needed, like being able to play on any device and keeping their information safe. That's why I recommended a browser-based game hosted on Linux, so players don't need a special app and the client can keep costs low. Considering the user's needs is important because if the software doesn't fit what people need, they won't use it, no matter how well it's built.

## My Approach to Designing Software
I started by breaking down the client's requirements, then compared different options before making a recommendation. In the future, I would keep using that approach, and I would also use more UML diagrams and talk with the client earlier to make sure I understand what they want before designing anything.

## AI Acknowledgment
I used Claude (Anthropic) to help draft and edit parts of the software design document and this README. I reviewed the work and made sure it matched the project requirements.

Anthropic. (2026). Claude (Opus 5.5 version) [Large language model]. https://claude.ai
