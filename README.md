# Development Environment Setup

## Overview
Setting up a local development environment with Cursor, Claude Code, Codex, 
and GitHub for the 100Hires Junior Growth Marketing Specialist role.

## Tools Installed
- **Cursor** (latest) — AI-first code editor, used as primary IDE
- **Claude Code Extension** — Installed via Cursor's built-in Extensions marketplace
- **Codex Extension** — Installed via Cursor's built-in Extensions marketplace
- **Git for Windows** (v2.54.0) — Version control system required for 
  repository management

## Setup Process

### 1. Cursor Installation
- Downloaded and installed Cursor from cursor.com

### 2. Extensions Setup
- Opened Extensions panel (`Ctrl+Shift+X`)
- Searched and installed **Claude Code** extension, authenticated via sidebar
- Searched and installed **Codex** extension, authenticated via sidebar

### 3. GitHub Repository
- Created a new public repository `100Hires_setup` on github.com
- Initialized with a README.md

### 4. Local Environment
- Installed Git for Windows v2.54.0
- Cloned the repository locally using Git Bash:
```bash
  git clone https://github.com/ShrutiChintalapati/100Hires_setup.git
```
- Opened the cloned repository in Cursor via File → Open Folder

## Challenges & Fixes

**Git not found in Command Prompt after installation**  
During installation, the default PATH option was set to "Use Git from 
Git Bash only" — switched it to the recommended option 
"Git from the command line and also from 3rd-party software" on reinstall. 
Used Git Bash as the terminal going forward since it worked out of the box.

**Cursor's built-in Git Clone (Ctrl+Shift+P) not working**  
Root cause was Git not being installed on the system at the time. 
Resolved by installing Git first, then using Git Bash to clone manually.