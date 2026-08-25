---
name: image2api-search
description: Use when current web search is needed through this image2api server. Call the configured HTTP search endpoint with a prompt and return the answer with source URLs.
---

# Image2API Search

Use this skill when the user asks for current web search, online lookup, recent information, or source-backed answers.

## Endpoint

POST http://127.0.0.1:8000/v1/search

Headers:

Authorization: Bearer image2api
Content-Type: application/json

Body:

{
  "prompt": "<search question>"
}

## Response

Use `answer` as the main response. Include URLs from `sources` when available.
