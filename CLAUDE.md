# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This folder contains `burger-finder.html` — a self-contained, single-file chat interface for discovering burger restaurants in Islamabad. No build step, no dependencies, no backend.

## Running locally

Requires Node.js (Python not available in this environment):

```bash
node -e "
const http=require('http'),fs=require('fs'),path=require('path');
http.createServer((req,res)=>{
  const f=path.join('E:/ClaudeTest3/Project 1',req.url==='/'?'/burger-finder.html':req.url);
  fs.readFile(f,(e,d)=>{if(e){res.writeHead(404);res.end('Not found');return;}res.writeHead(200,{'Content-Type':'text/html'});res.end(d);});
}).listen(8080,()=>console.log('http://localhost:8080/burger-finder.html'));
"
```

Or simply open `burger-finder.html` directly in a browser (double-click) — it works as a local file too.

## Architecture

Everything lives in one HTML file with three sections:

1. **Mock data** (`restaurants` array, ~line 220) — 15 restaurant objects, each with `name`, `location`, `area`, `rating`, `priceRange`, `specialties`, `burgerTypes`, `review`, and `tags`.

2. **Response engine** (`getResponse()`, ~line 320) — keyword-matching function. Checks input against: specific restaurant names → area keywords → burger type keywords → intent keywords (top/best, budget, spicy, etc.). Falls back to 3 random picks.

3. **Chat UI** (HTML/CSS + `sendMessage()` / `appendMessage()`) — ChatGPT-style dark theme. User messages right-aligned, bot messages left. Typing indicator shown for 700–1100 ms before response renders.

## Extending

- **Add a restaurant:** append an object to the `restaurants` array following the existing schema. The `area` field is a comma-separated string matched against area keywords in `getResponse()`.
- **Add a keyword intent:** add a new `if` block in `getResponse()` before the fallback, using a regex against `q` (the lowercased input).
- **Change styling:** all styles are in the `<style>` block at the top of the file; CSS variables are not used — edit values directly.
