# Inline completions without Github Copilot

1. Use Built-In Local Completion (Free)
    - `Settings` > `Editor` > `General` > `Code Completion` > `Inline` >
       check `Enable inline completion using language models` > select `Local`
    - This uses PyCharm's bundled local model completely free, leaving your AI Assistant / Junie settings untouched
2. Use a CLI Bridge Plugin (Uses Your Claude Pro/GPT Plus Subscription). 
    - to get Claude or GPT inline suggestions using the subscription you already pay for 
    - install  [not popular] `Claudex Autocomplete` or `Claude/Codex Sub Autocomplete` from the Marketplace
    - these plugins bypass the API key requirement by routing requests through the authenticated claude or codex CLI on your machine


# JetBrains Air

> JetBrains' built-in multi-agent workspace and orchestration system

referred as `Air` in the IDE

- bundled directly into PyCharm starting with version 2026.3 (and available as a plugin in 2026.2)

---

- Multi-Agent Support (Bring Your Own Subscription)
  - Air automatically detects local coding agents installed on your machine (like claude or codex) and supports additional agents via the Agent Client Protocol (ACP). 
  - You can run them using your existing Claude Pro or ChatGPT Plus subscriptions or your own API keys—no paid JetBrains AI subscription is required for local sessions. 
- Free Built-In AI (Junie Lite). 
  - If you sign in with a free JetBrains Account, Air includes free access to Junie Lite for everyday coding tasks and quick Q&A without needing any paid subscription. 
- Parallel Sessions & Git Worktrees. 
  - You can launch multiple agent sessions at the same time in isolated Git worktrees. This lets one agent refactor a module while another writes unit tests without conflicting with your active files. 
- IDE-Native Code Review & Diffs. 
  - When an agent finishes a task, Air opens a dedicated diff review panel. You can leave inline comments directly in the editor gutter on specific lines and send those notes back to the agent to fix before committing. 
- Cloud & Mobile Handoffs. 
  - Beyond local execution, Air connects to Air Cloud, Air Teams, and the JetBrains Air mobile app, allowing you to start an agent task in PyCharm, close your laptop, and monitor or steer the agent from your browser or phone.
- Inline ghost text stays separate. 
  - Air handles prompt-driven, multi-file tasks rather than real-time typing predictions. 
  - PyCharm's built-in Full Line Code Completion (or any third-party autocomplete plugin you install) continues to run independently in the editor alongside Air. 

---


