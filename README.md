# Dine Cafe

A cinematic scroll-story website for a coffee house: loading counter, scroll-scrubbed coffee film, photo menu of Italian and European coffees with cart and order confirmation, moving gallery, and a table booking schedule.

Plain HTML, CSS and JavaScript in `index.html`. No build step.

- `f/a`, `f/b`, `f/c`: video frames played on scroll
- `img/`: menu and gallery photos

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly from disk will not load the film frames.

## Deploy

Import this repository on Vercel. Framework preset: **Other**. No build command, output directory is the root.

## Credits

Photos and video footage from [Pexels](https://www.pexels.com), used under the Pexels license. Menu, prices, address and phone number are sample content. Orders and bookings are a demo and are not sent anywhere.
