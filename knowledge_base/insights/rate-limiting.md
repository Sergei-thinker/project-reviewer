# Rate Limiting Issues with Claude Agent SDK

**Date:** 2026-02-23
**Severity:** High (blocks autonomous operation)

## Problem

Claude Agent SDK throws `Unknown message type: rate_limit_event` and crashes the session.
This happens because the SDK doesn't handle `rate_limit_event` messages from the API.

## Root Cause

- The SDK's `receive_response()` async generator encounters a message type it doesn't recognize
- It raises an exception instead of gracefully handling/ignoring the rate limit event
- Opus 4.6 hits rate limits more aggressively than Sonnet models

## Fix Applied

In `agent.py`:
1. Added `else: pass` branch in the message type handler to skip unknown types
2. Added exception handler that detects rate_limit/unknown message errors, waits 60s, returns "continue"

## Limitation

The fix restarts the session (fresh context) after each rate limit hit.
This means the initializer session never completes in one go — it gets a few tool calls done,
then restarts from scratch.

## Recommendations

- Use `claude-sonnet-4-5-20250929` for autonomous agent work (lower rate limits)
- Or upgrade subscription tier for higher Opus rate limits
- Long-term: SDK needs native rate_limit_event handling with automatic retry
