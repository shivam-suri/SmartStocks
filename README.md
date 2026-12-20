# SmartStocks

Search for a ticker to see its latest quote alongside a chart of historical prices. A React client sends the symbol to an Express server, which retrieves quote and time series data from Twelve Data.

## Run locally

Install Node.js and npm. Use your own Twelve Data API key. In your local copy of [server/index.js](server/index.js), replace the `TDKEY` assignment with `const TDKEY = process.env.TWELVE_DATA_API_KEY;`. Set that variable in the server terminal before starting the API.

Start the API on port 9000 from the repository root.

```sh
cd server
npm ci
npm start
```

In another terminal, start the React client from the repository root.

```sh
cd client
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000) and search for a symbol such as `AAPL`.

## How a search works

The [search component](client/src/Components/navbar.jsx) submits a symbol to `POST /post_name`. It then reads the quote from `/stockdata` and the chart values and labels from `/chartdata` and `/labeldata`.

The server keeps the latest result in shared memory. Run one search at a time, since a second search can overwrite the first result.
