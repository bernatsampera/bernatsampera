I'm an AI engineer at MAAT, a company that makes software for martial arts gyms. Most of my work is in two areas.

### AI agents in production

The MAAT Admin Agent lets gym owners ask questions and give tasks in plain language. It answers from their own data, and it is live for all MAAT gyms, around 600 ([how we built it](https://samperalabs.com/posts/how-we-built-the-maat-admin-agent)).

Also at MAAT: schedule import, where a photo of a gym schedule becomes editable classes ([article](https://samperalabs.com/posts/gym-schedule-image-to-classes)).

### Shared knowledge for people and agents

An agent needs to know the project or the company before it can do useful work. Most of that knowledge sits in people's heads or in scattered documents, so each new session starts from zero. I work on systems that keep it in one place and up to date, for the team and for the agents:

- [gcontext](https://github.com/bleak-ai/gcontext) (open source): a handbook for a code project. After each coding session it adds what the session learned, and the next session starts with it.
- MAAT Brain: the same idea for a whole company. Knowledge and approved procedures in one place, used by the team and by AI agents. Support staff now resolve tasks that needed a developer before ([article](https://samperalabs.com/posts/building-an-ai-brain-at-maat)).

### More open source

- [event-deep-research](https://github.com/bernatsampera/event-deep-research): a research agent that turns the life of a historical figure into a timeline (LangGraph)
- [ralph-template](https://github.com/bernatsampera/ralph-template): run a coding agent on tasks you write in markdown
- [cmux-chat](https://github.com/bernatsampera/cmux-chat): shows Claude Code and Codex chats rendered above their terminals

Writing: [samperalabs.com](https://samperalabs.com)
