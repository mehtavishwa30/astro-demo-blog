---
id: "0001"
title: Workers Fundamentals Introduced
date: 2026-06-09
lesson: 0001-your-first-cloudflare-worker
---

## What Was Taught

- Cloudflare Workers run at the edge (300+ cities), triggered by HTTP requests
- A Worker is a fetch handler: receives `Request`, returns `Response`
- The three fetch parameters: `request`, `env`, `ctx`
- `env` is where bindings (Durable Objects, secrets, KV) are injected
- Workers are stateless — the Worker is the "front door"; Durable Objects are the "room"
- Tools: `npm create cloudflare@latest`, `wrangler dev`, `wrangler deploy`

## Key Insight

Workers themselves are stateless. State (chat messages, connected users) lives in Durable Objects. The Worker's only job in a chat app is to receive the request and route it to the correct Durable Object instance (chat room).

## Zone of Proximal Development

User has never used Workers. Needs to understand the fetch handler model before Durable Objects make sense.

## Next

Lesson 2: What are Durable Objects and why do they exist? (The problem Workers alone can't solve.)
