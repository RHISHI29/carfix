# CarFix

A car diagnosis website. Pick your car's year, make and model (or enter a VIN), see a 3D diagram of its layout, describe the problem, and get:

- the most likely causes and where they are on the car
- the parts needed, with estimated prices in your currency (labour not included)
- live recalls and owner complaints for your car (NHTSA)
- the closest dealers for your car's brand, with links to their websites

## Run locally

```
node server.js
```

Then open http://localhost:5173.

## Data sources

- Vehicle models, VIN decoding, recalls and complaints: NHTSA (US government)
- Exchange rates: open.er-api.com
- Dealer locations: OpenStreetMap
