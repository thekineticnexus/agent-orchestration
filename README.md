# Agent Orchestration for Game Development

A sanitized case study of the local Codex and Claude Code workflow used around a Roblox Studio and Rojo workspace.

1. Assign each agent an explicit set of files and a concrete deliverable.
2. Keep temporary work separate from the live source tree.
3. Verify the staged change locally and review the result in Studio when the change affects play or visuals.
4. Record the commands that ran, the observed result and any checks still pending.
5. Hand off the current state and evidence before switching agents or sessions.

The workflow addresses overlapping edits, context drift and confidence in visual changes. It combines local Git and shell checks with Studio tooling exposed through MCP. The example handoff uses a fictional project to demonstrate the structure without sharing internal sessions.
