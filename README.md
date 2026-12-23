# Vercel Agent Desktop for JetBrains Air

This repository contains a demo agent plugin for JetBrains Air. It uses Vercel Agent Desktop to inspect desktop apps and interact with their controls.

## Requirements

- Use a **JetBrains Air 271 nightly** build. Only 271 nightly builds support this demo.
- The demo currently does not work on **macOS**.

## Install

1. In Air, open **Settings → AI → Agent Plugins → Manage registries… → Add…**.
2. Select **URL** and enter `https://github.com/zmaks/vercel-agent-desktop-plugin-demo`.
3. Give the registry a name and confirm. Wait for its status to show **Ready**.
4. Return to **Agent Plugins** and select **Install** on the **Vercel Agent Desktop** card.
5. Choose the current project or all projects, then approve the installation.

## Try the demo

Start a new Air chat and select **Desktop** from the mention menu. Ask the agent to list the controls in a desktop app you already have open.

To get a newer copy, refresh the registry in **Manage registries…** and select **Update** on the plugin card when it appears.

## About

Air reads [registry.json](registry.json) to locate the plugin and supplies the CLI path to the skill. [Vercel Agent Desktop](https://github.com/vercel-labs/agent-desktop)
