# Doppel

Doppel connects Claude to the Doppel digital risk protection platform. Ask Claude to search and triage brand-protection alerts, review their evidence and related alerts, move alerts between queues, add comments, request takedowns, manage tags and protected assets, and look up Doppel product documentation. Every request is scoped to the Doppel organization you connect with, and what Claude can read or change follows your existing Doppel role and permissions.

## What it sends and where

The plugin adds one remote MCP server, hosted by Doppel at https://mcp.doppel.com/mcp. It runs nothing on your computer. Claude sends the details of your Doppel requests to that server over HTTPS: alert searches, alert and takedown identifiers, new alert entities, comments, tag names and descriptions, asset values, brand names, takedown justifications, and documentation questions. Results come from your own organization's Doppel data. The plugin sends nothing to any other destination and stores nothing.

## Actions that change data

Some tools change data in your Doppel organization: creating, archiving, or moving alerts, requesting takedowns, adding comments, changing an alert's brand, and creating or updating tags and assets. Claude asks before each of these by default. Keep that approval on, and review outputs before acting on them, especially before approving a takedown.

## Access

Doppel MCP is in beta and is enabled per organization. If your organization doesn't have it, ask your Doppel contact to turn it on.

## Terms

Use of Doppel is subject to the [Doppel Platform Agreement](https://www.doppel.com/legal/platformagreement) and the [Doppel Data Processing Addendum](https://www.doppel.com/legal/dpa). Your use of Claude is governed by Anthropic's terms. Don't use this plugin to make automated decisions about individuals that have legal or similarly significant effects.

## Support

Report security issues to security@doppel.com. Doppel customers can reach support through their usual Doppel channels.
