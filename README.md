# Burger Finder Islamabad

A single-file chat interface for discovering burger restaurants in Islamabad. No build step, no dependencies, no backend.

## Usage

Open `burger-finder.html` directly in a browser, or serve locally:

```bash
node -e "
const http=require('http'),fs=require('fs'),path=require('path');
http.createServer((req,res)=>{
  const f=path.join(__dirname,req.url==='/'?'/burger-finder.html':req.url);
  fs.readFile(f,(e,d)=>{if(e){res.writeHead(404);res.end('Not found');return;}res.writeHead(200,{'Content-Type':'text/html'});res.end(d);});
}).listen(8080,()=>console.log('http://localhost:8080/burger-finder.html'));
"
```

## Features

- 15 burger restaurants with ratings, price ranges, and reviews
- Filter by area (F-7, F-6, DHA, Blue Area, Centaurus, and more)
- Filter by burger type: chicken, beef, smash, desi, crispy, gourmet, spicy, BBQ, budget
- Conversational chat UI with typing animation and starter suggestions

## Stack

Pure HTML/CSS/JS — no frameworks, no APIs, no build tools.
