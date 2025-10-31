# TRUE MVP Architecture

## Frontend (Bare Minimum)
- **React** + **TypeScript** + **Tailwind**
- **Fetch API** - Built into browsers, no axios needed!
- **recharts** - For the graph (lightest option)
- **No state management library** - Just useState and props

## Backend (Simplest That Works)
- **Node.js** + **TypeScript** 
- **Express** - You need this for routing
- **node-postgres (pg)** - Direct PostgreSQL connection
- **Built-in fetch** (Node 18+) - No axios needed!
- **child_process** - To run Python scripts

## Database
- **Supabase** - Handles PostgreSQL hosting
- **4 simple tables** - Created manually via Supabase UI

## Python ML (Minimal)
- **scikit-learn** + **pandas** + **numpy**
- **yfinance** - Free stock data
- **No Flask** - Just scripts that print JSON to stdout