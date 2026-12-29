# Astra Modes for Codex

An unofficial Codex skill that helps you choose a prompt from [Astra Vault](https://astramodes.xyz/), the collection of 512 prompts by [@zynexsol](https://x.com/zynexsol). See [the original launch post](https://x.com/zynexsol/status/2137180397561868638) for the collection it builds on.

## How it works

- Codex checks a category index and suggests one mode that fits the task.
- It waits for your approval before loading that mode’s prompt. If you decline, the task continues in normal chat.
- If you already know which mode you want, ask for it by name to skip the suggestion.

A mode changes the instructions Codex follows for a task. It does not switch models, change reasoning settings, or grant new tool permissions.

## Install

If you have access to this repository, ask Codex to run:

```text
$skill-installer install https://github.com/ARYANJATHAR/astra-modes/tree/main/skills/astra-modes
```

Start a fresh Codex session. If the skill is already installed, skip installation.

## Try it

```text
$astra-modes Help me compare two job offers. Suggest a mode first.
```

Automatic suggestions depend on Codex skill selection. Local prompt lookup works offline. Tasks requiring current information may still use the web.

## Credits and permissions

**Astra Vault and its prompts are by @zynexsol.** This project adds the Codex skill, category indexes, and the workflow for selecting and approving prompts. It is not an official OpenAI or Astra Vault project.

Redistribution permission for the bundled prompt collection has not been verified. Do not treat this repository as granting a license to republish the prompts; refer readers to the original Astra Vault site.
