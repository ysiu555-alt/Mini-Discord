# Mini Discord Bot

A small Discord bot that greets new members and assigns them a role automatically.

## What it does

- Sends a welcome message to a specified channel when someone joins
- Assigns a configured role to every new member
- Optionally restricts operation to a single server

## Setup

```bash
npm install
```

Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

| Variable | Required | Description |
|---|---|---|
| `DISCORD_TOKEN` | yes | Bot token from the Discord Developer Portal |
| `WELCOME_CHANNEL_ID` | yes | Channel where welcome messages are sent |
| `AUTO_ROLE_ID` | yes | Role assigned to new members |
| `GUILD_ID` | no | Restrict the bot to one server |
| `WELCOME_TEXT` | no | Custom welcome message (default: `Welcome to {guild}, {user}! 🎉`) |

Welcome text supports three placeholders: `{user}` (mention), `{username}` (plain name), `{guild}` (server name).

## Running

```bash
npm start
```

The bot requires **Manage Roles** permission and its role must be positioned above any role it assigns in the server's role hierarchy.
