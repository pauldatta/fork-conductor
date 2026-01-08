# Project Conductor Skill

**Measure twice, code once.**

Project Conductor is a Gemini CLI **Agent Skill** that enables **Context-Driven Development**. It turns the Gemini CLI into a proactive project manager that follows a strict protocol to specify, plan, and implement software features and bug fixes.

Instead of just writing code, Conductor ensures a consistent, high-quality lifecycle for every task: **Context -> Spec & Plan -> Implement**.

> **Note: From Extension to Skill**
>
> This repository has been converted from a standard Gemini CLI Extension (using slash commands) to an **Agent Skill** (using natural language).
>
> **What changed?**
> *   **Old way:** You typed `/conductor:newTrack` or `/conductor:implement`.
> *   **New way:** You just say *"I want to add a new feature"* or *"Implement the login track"*. The agent autonomously decides when to use the Conductor workflow based on your intent.
>
> This aligns with the [Agent Skills standard](https://agentskills.io) for more fluid, agentic interactions.

## Features

- **Plan before you build**: Create specs and plans that guide the agent for new and existing codebases.
- **Maintain context**: Ensure AI follows style guides, tech stack choices, and product goals.
- **Iterate safely**: Review plans before code is written, keeping you firmly in the loop.
- **Work as a team**: Set project-level context for your product, tech stack, and workflow preferences that become a shared foundation for your team.
- **Build on existing projects**: Intelligent initialization for both new (Greenfield) and existing (Brownfield) projects.

## Installation

This is an Agent Skill for the Gemini CLI. To install it:

1.  Navigate to your skills directory (global or project-local):
    ```bash
    # Global (available in all projects)
    mkdir -p ~/.gemini/skills
    cd ~/.gemini/skills

    # OR Project-local
    mkdir -p .gemini/skills
    cd .gemini/skills
    ```

2.  Clone this repository:
    ```bash
    git clone https://github.com/pauldatta/fork-conductor conductor
    ```

## Usage

Unlike extensions which required specific slash commands, Skills are activated by **natural language** when the agent detects a relevant intent.

### 1. Set Up the Project
**Say:** *"Set up this project using conductor"* or *"Initialize the conductor workflow."*

Conductor helps you define the core components of your project context:
- **Product**: Define project context (e.g. users, product goals, high-level features).
- **Tech stack**: Configure technical preferences.
- **Workflow**: Set team preferences (e.g. TDD, commit strategy).

### 2. Start a New Track (Feature or Bug)
**Say:** *"Add a new feature for [description]"* or *"I need to fix a bug where [description]."*

This initializes a **track** — a high-level unit of work. Conductor generates:
- **Specs**: The detailed requirements for the specific job.
- **Plan**: An actionable to-do list containing phases, tasks, and sub-tasks.

### 3. Implement the Track
**Say:** *"Implement the [feature name] track"* or *"Let's build it."*

Your coding agent works through the `plan.md` file, checking off tasks as it completes them.

### 4. Check Status
**Say:** *"What is the project status?"* or *"How far along are we?"*

Conductor will analyze the `tracks.md` and active plans to give you a progress report.

## Directory Structure

Conductor maintains its state in the `conductor/` directory of your project:
- `conductor/product.md`
- `conductor/product-guidelines.md`
- `conductor/tech-stack.md`
- `conductor/workflow.md`
- `conductor/tracks.md`
- `conductor/tracks/<track_id>/` (Specs and Plans)

## Legal

- License: [Apache License 2.0](LICENSE)
