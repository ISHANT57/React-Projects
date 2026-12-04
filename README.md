# React Projects

Practice projects I built while learning React.

## What it is

This repo holds small React apps I made while learning the basics: components, props and state, hooks, the Context API, routing, and fetching data from public APIs. They are practice projects, not finished products. Each folder is its own Vite app with its own `package.json`.

## What's inside

| Project | Description |
|---------|-------------|
| [Recipe-App](Recipe-App/) | Search recipes from [TheMealDB](https://www.themealdb.com/api.php), open a recipe's details, and bookmark recipes (saved in `localStorage`). It also has an "add recipe" form that keeps recipes in React context, plus login and register pages that are UI only (no real authentication). |
| [Weather App](Weather%20App/) | Search a city and see its current temperature, humidity and wind speed from the [OpenWeatherMap](https://openweathermap.org/api) API. |

## Tech stack

- React 19 with Vite
- JavaScript (ES6+), JSX
- React Router DOM and the Context API (Recipe-App)
- Tailwind CSS (Recipe-App), plain CSS (Weather App)
- ESLint

## How to run

You need Node.js and npm.

```bash
git clone https://github.com/ISHANT57/React-Projects.git
cd React-Projects/Recipe-App      # or: cd "React-Projects/Weather App"
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

The Weather App needs an OpenWeatherMap API key. It is currently set in `src/components/Weather.jsx`.

## Thanks

Thanks to Hitesh Choudhary and the Chai aur Code community, whose React lessons I followed while building these projects.
