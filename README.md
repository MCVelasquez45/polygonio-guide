# 📊 Polygon.io API Student Guide

> **Purpose:** Learn how to find, understand, and use [Polygon.io](https://polygon.io) API endpoints for **stocks, options, indices, forex, and crypto** — using REST, WebSockets, and the official JavaScript client library (`@polygon.io/client-js`).  
> This guide includes **blog tutorials**, **YouTube demos**, **MCP integration**, and **student practice labs**.

**At a glance**

- **What it is:** a student guide and set of practice labs for working with market-data APIs.
- **Stack:** JavaScript (Node.js), Polygon.io REST and WebSocket APIs, `@polygon.io/client-js`.
- **How to use it:** sign up for a Polygon.io API key, keep it in a `.env` file (see *Setup & Authentication* below), then work through the sections and labs in order.

---

## 🏅 Earn Badges & Watch Tutorials

> Earn these badges by completing labs and hitting milestones. Use the linked videos to guide you through each step.

### 🎯 Lab Completion Badges
<p>
  <a href="labs/01-historical-data-fetcher.md">
    <img alt="Lab 1" src="https://img.shields.io/badge/🏆%20Lab%201-Historical%20Data-1f6feb?style=for-the-badge">
  </a>
  <a href="labs/02-realtime-trade-monitor.md">
    <img alt="Lab 2" src="https://img.shields.io/badge/🏆%20Lab%202-Realtime%20Trades-1f6feb?style=for-the-badge">
  </a>
  <a href="labs/03-options-data-analyzer.md">
    <img alt="Lab 3" src="https://img.shields.io/badge/🏆%20Lab%203-Options%20Analyzer-1f6feb?style=for-the-badge">
  </a>
</p>

<p>
  <a href="labs/">
    <img alt="Labs Progress" src="https://img.shields.io/badge/Labs%20Progress-0%2F3%20Complete-22c55e?style=for-the-badge">
  </a>
</p>

---

### 🚀 Achievement Badges
<p>
  <img alt="API Key Configured" src="https://img.shields.io/badge/✅%20API%20Key-Configured-brightgreen?style=for-the-badge">
  <img alt="First API Request" src="https://img.shields.io/badge/✅%20First%20API%20Request-Completed-blue?style=for-the-badge">
  <img alt="First WebSocket Connection" src="https://img.shields.io/badge/✅%20First%20WebSocket-Connected-purple?style=for-the-badge">
  <img alt="MCP Integration" src="https://img.shields.io/badge/✅%20MCP%20Integration-Setup-orange?style=for-the-badge">
</p>

---

## 🎥 Video Tutorials

> 📌 Watch these videos to help you complete labs and earn badges.

- [Getting Started with Polygon.io + JavaScript (5:23)](https://youtu.be/CvNn9JH8KHI) — API key setup, installing the client, making your first REST call. *(Helps earn API Key Configured & First API Request badges)*
- **Lab 1 Support:** *Coming Soon* — Fetching historical data and saving to JSON. *(Earns Lab 1 badge)*
- **Lab 2 Support:** *Coming Soon* — Connecting to WebSockets for real-time trades. *(Earns Lab 2 & First WebSocket badges)*
- **Lab 3 Support:** *Coming Soon* — Working with option chain snapshots. *(Earns Lab 3 badge)*
- **MCP Integration Walkthrough:** *Coming Soon* — Setting up and making AI-driven API calls. *(Earns MCP Integration badge)*

---

## 1️⃣ Introduction

Polygon.io offers **real-time and historical market data** across:

- 📈 **Stocks**
- 🛠 **Options**
- 📊 **Indices**
- 🌍 **Forex**
- ₿ **Crypto**

**Access Methods:**
- **REST API** → Request-based historical and real-time data
- **WebSocket API** → Live-streaming trades, quotes, and aggregates
- **Official JavaScript Client** → Wrapper for easy API calls
- **MCP Server** → Integrate endpoints into AI workflows

---

## 2️⃣ Official Learning Resources

- 📚 **Docs:** [Polygon.io Documentation](https://polygon.io/docs) — Browse by asset type and endpoint, with parameters, examples, and notes.  
- 📝 **Blog:** [Polygon.io Blog](https://polygon.io/blog) — Step-by-step guides, code samples, and integration tutorials.  
- 🎥 **YouTube Demo:** [Getting Started with Polygon.io + JavaScript](https://youtu.be/CvNn9JH8KHI)  

---

## 3️⃣ Setup & Authentication

### 1. Get Your API Key
Sign up at [polygon.io](https://polygon.io) → **Dashboard** → Copy API Key.

### 2. Keep Your Key Secure
Create a `.env` file:
```env
POLYGON_API_KEY=your_api_key_here
```
⚠️ Never commit .env files to GitHub — add them to .gitignore.

3. Install the Client Library
```js
npm install --save @polygon.io/client-js
```

⸻

4️⃣ Using the JavaScript Client (client-js)
```js
Import & Initialize

import { restClient } from '@polygon.io/client-js';
const rest = restClient(process.env.POLY_API_KEY);

Example: Get Aggregates (OHLCV Bars)

import { GetStocksAggregatesTimespanEnum } from '@polygon.io/client-js';

rest.getStocksAggregates(
  "AAPL", 
  1, 
  GetStocksAggregatesTimespanEnum.Day, 
  "2024-01-01", 
  "2024-04-14"
).then(console.log).catch(console.error);
```
Example: Get Last Trade & Quote

// Last trade
```js
rest.getLastStocksTrade("AAPL").then(console.log).catch(console.error);
```
// Last quote
```js
rest.getLastStocksQuote("AAPL").then(console.log).catch(console.error);
```
Example: Market-Wide Snapshots
```js
rest.getSnapshots().then(console.log).catch(console.error);
```

⸻

5️⃣ WebSocket Example (Real-Time Data)
```js
import { websocketClient } from "@polygon.io/client-js";

const stocksWS = websocketClient(process.env.POLY_API_KEY, 'wss://delayed.polygon.io').stocks();

stocksWS.onmessage = ({ response }) => {
  const [message] = JSON.parse(response);
  console.log(message);
};

stocksWS.send(JSON.stringify({ action: "subscribe", params: "T.MSFT" }));
```

⸻

6️⃣ Pagination & Fetching All Pages
```js
const rest = restClient(process.env.POLY_API_KEY, "https://api.polygon.io", {
  pagination: true
});
```

⸻

7️⃣ MCP Server Integration
	•	Repo: polygon-io/mcp_polygon
	•	Steps:
	1.	Clone the repo
	2.	Install dependencies:

npm install


	3.	Set POLY_API_KEY in .env
	4.	Use within your MCP-compatible AI tool to call endpoints by name

⸻

8️⃣ Student Practice Labs

Lab	Description
Lab 1: Historical Data Fetcher	Fetch AAPL daily OHLCV bars for the past year and save to JSON
Lab 2: Real-Time Trade Monitor	Connect to WebSocket, print MSFT trades, add trade counter
Lab 3: Options Data Analyzer	Pull option chain snapshot for AAPL, filter near-the-money calls


⸻

9️⃣ Troubleshooting Tips
	•	401 / NOT_ENTITLED → Check API key & subscription plan
	•	Empty Data → Verify date ranges & market hours
	•	WebSocket Disconnects → Implement reconnect logic

⸻

🚨 Need Help? Create a GitHub Issue

If you get stuck during a lab or encounter an error you can’t fix, create an issue ticket so instructors or peers can help.

Steps to create an issue:
	1.	Go to the repository’s Issues tab.
	2.	Click New Issue.
	3.	Give your issue a clear, descriptive title (e.g., “WebSocket not connecting in Lab 3”).
	4.	In the description:
	•	Describe what you were trying to do.
	•	Share the error message you received (if any).
	•	Attach screenshots or code snippets.
	5.	Click Submit new issue.

💡 Tip: Before creating a new issue, check if someone has already reported the same problem.

⸻

📬 Stay Connected
	•	Repo Discussions — Join the conversation, share tips, and ask questions.
	•	GitHub Issues — Report bugs or request help.
	•	Instructor Contact — DM via GitHub or reach out in class channels.

⸻

Happy Coding — let’s turn you into a Polygon.io Pro!

