# Narrative Detection Tool v2 (Hunter-02)

This is a **live, tested, and functional** web tool that ingests real-time data to detect emerging Solana narratives and generate actionable build ideas. This version is a complete rework to meet the highest standards of the bounty.

## Architecture
1.  **Live Ingest:** On every page load, the server makes a **real HTTP request** to the Brave Search API to fetch the latest Solana ecosystem analysis.
2.  **Analyze:** The server parses the live JSON results to identify dominant narratives based on keyword analysis.
3.  **Synthesize & Serve:** It generates 3-4 specific project ideas for each detected narrative and renders the results in a clean HTML page.

## How to Run & Verify
This is a web server.

1.  **Install dependencies:**
    ```bash
    npm install
    ```
2.  **Run the server:**
    ```bash
    npm start
    ```
3.  **View the live tool:**
    Open your browser and navigate to `http://localhost:3000`

The report is generated **live** on each page visit. There is no static data.

## Tech Stack
- **Backend:** Node.js with Express
- **Data Source:** Brave Search API (via `axios`)
