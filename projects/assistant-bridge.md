[← Profile](https://github.com/davidnwanolue)

# A second opinion without a second editor

While working on Brick Derby, I kept copying updates between two coding assistants. I wanted them to ask each other questions while keeping one editor in charge of Roblox Studio.

## How a question travels

`Claude Code` → `local MCP tool` → `fresh Codex session` → `reply`

The reverse direction works too. The Node.js bridge uses the Model Context Protocol (MCP) to expose a question tool to each assistant. The receiving session gets the question, without the original chat history. It can return advice but has no project editing tools.

## Why the handover is separate

A new session cannot tell who is editing a game. I chose an Obsidian note so I could also read the handover myself. The helper records the owner and checks the revision before accepting an update.

Imagine both assistants read a free status. Claude claims the session. Codex tries to claim it using the earlier revision. The helper rejects that update and asks for a fresh read. This only protects assistants following the workflow. It cannot stop a manual edit inside Studio.

## My contribution and checks

I defined the two-way consultation workflow and asked for shared memory. Codex generated the bridge and helper code and ran the checks. Live requests returned answers in both directions. Tests on a disposable note covered stale revisions, competing claims and releasing a claim as the wrong owner.

The implementation and personal vault stay private. A useful next test would be to simulate a process exiting halfway through a handover.
