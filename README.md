# Agent Hub

**A tiny team of cute AI agents that lives at the edge of your screen.**

Each agent is a little 3D blob with its own face, colour, job and personality. Click one to chat. The CEO can hand tasks to the others and put their answers together for you.

![Agent Hub demo](images/demo.gif)

> Built with Claude. I designed the agents, the features and how the team works together, tested it every day and kept improving it. Claude wrote the code.

## Meet the team

| | Agent | Role | What they do |
|---|---|---|---|
| 🔵 | **Blue** | CEO | Your stand-in. Splits big requests into tasks, hands them to the team, and combines the answers into one plan. |
| 🟡 | **Yellow** | COO | Plans, checklists and follow-ups. Never guesses dates. |
| 🔴 | **Red** | CTO | Code, tools and debugging, step by step. |

<p>
  <img src="images/chat-ceo.png" width="32%" alt="The CEO combines the team's answers into one plan">
  <img src="images/chat-coo.png" width="32%" alt="A task from the CEO shows up in the COO's own chat">
  <img src="images/chat-cto.png" width="32%" alt="The CTO's answer to the same request">
</p>

*Left: Blue (CEO) combines the team's answers. Middle and right: the tasks Blue sent show up in Yellow's and Red's own chats.*

Want more? Press **+** to make your own agent: pick a shape, a face, a colour, a name, a job and a personality.

<p>
  <img src="images/new-agent.png" width="48%" alt="Make a new agent: shape, face, colour, name, job">
  <img src="images/memory.png" width="48%" alt="Memory and lessons you can read and edit">
</p>

*Left: make your own agent. Right: what an agent remembers and the lessons it learned from your feedback.*

## Features

- **Floating bubble bar** like chat heads: stays on top at the side of your screen, drag it up or down, shrink it to a single small bubble, or open a chat full screen.
- **One chat per agent**, each with its own model (Haiku, Sonnet, Opus or Auto) and effort level.
- **Attach files**: images, PDFs (text and scanned pages) and text files.
- **Reply point by point**: select any part of a message and press **Reply** (or use the reply button on a whole message). Each quote gets its own reply box, so you can answer several points in one message.
- **The CEO delegates**: Blue sends tasks to teammates in parallel, and each task also shows up in that teammate's chat.
- **Memory**: agents save lasting facts about you. Some facts are shared with the whole team ("team knowledge"), others stay with one agent. You can read and edit every memory.
- **Learns from your feedback**: when you correct an agent, it writes a short rule for next time. Similar rules are merged, and each agent keeps at most 20, so memory never piles up.
- **Weekly update**: every Sunday evening the CEO writes a short journal of your week in your own voice (or type `/week`).
- **Saves tokens**: long chats are summarised automatically, `/new` starts a fresh topic, `/clear` clears a chat.
- **Shortcut**: `Ctrl + Shift + Space` shows or hides the bar.

## How it works

Agent Hub is a single `index.html` that runs as a **Claude artifact** and can be installed as a desktop app from the Claude desktop app. It uses three Claude artifact capabilities:

| Capability | Used for |
|---|---|
| `sample` | Talking to Claude for each agent (with tools for memory, lessons and delegation) |
| `db` | Saving agents, chats, memory and lessons (private to you) |
| `desktop` | The floating window, shortcut, tray icon and notifications |

There is no server and no API key. Each agent is a persona plus its own memory, sent to Claude with the right tools:

```
You ──► Blue (CEO) ──assign_task──► Yellow (COO)
                     └─assign_task──► Red (CTO)
          ◄── combined plan ──────────┘
```

*Screenshots use a demo team with made-up chats.*

## Try it yourself

1. In the Claude desktop app, open a chat and attach `index.html`.
2. Ask Claude: *"Create an artifact from this file, with the `desktop`, `sample` (images on) and `db` (owner only) capabilities."*
3. Open the artifact, choose **Install as app** from its menu, then open the app and press the rocket button to turn on floating mode.

Requires a Claude plan with artifacts and the Claude desktop app. Platform features may change.

## Ideas to build on

- Connect an agent to your own tools (calendar, notes, task manager) through Claude connectors.
- A reviewer agent that checks the team's work before you see it.
- Let agents hand off hands-on work to Claude Code on your computer.
- More shapes, faces and little animations.

Pull requests and forks are welcome.

## License

MIT
