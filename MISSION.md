# Mission

## Goal

Build a real-time chat application using Cloudflare Durable Objects and WebSockets.

## Why

The user wants to build a working chat app — a concrete, real-world project that requires understanding stateful, coordinated, persistent connections at the edge.

## Background

- **Cloudflare Workers**: Never used before
- **TypeScript/JavaScript**: Intermediate (comfortable with async/await, classes, modules)

## Success Criteria

The user can build a functional real-time chat app where:
- Multiple users can connect via WebSocket
- Messages broadcast to all connected clients in real-time
- State persists across connections (message history)
- The app is deployed on Cloudflare's edge network

## Learning Path

1. Cloudflare Workers fundamentals (fetch handler, wrangler, deploy)
2. Durable Objects — what they are and why they exist
3. Durable Object storage (SQLite)
4. WebSockets with Durable Objects
5. WebSocket Hibernation (cost-efficient persistent connections)
6. Building and deploying the full chat app
