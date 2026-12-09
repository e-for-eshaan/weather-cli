# sun: a weather CLI in Go

`sun` prints today's weather, hour by hour, in your terminal. Rainy hours show up red.

## Why this exists

I was the only one on my team who lived in Gurgaon. Everyone else had to commute *into* Gurgaon, and if you have driven through Gurgaon traffic, you know the weather decides your day. A bit of rain and a 40-minute drive becomes two hours of standing water and honking.

We were hybrid, so anyone could work from home when the weather turned. That made me the team's weather station. Every morning someone would text: *"Should I come in today?"*

So every morning I would look outside and answer. Sometimes I said it was sunny, and then it rained anyway, and somebody spent their evening wading to the car. After a few of those I stopped trusting the sky. My answers turned into: *"It's sunny right now, but there's rain in the forecast, so be careful."* I needed the forecast, not the window.

I'm a developer, and a CLI was the only solution that came to mind. CLIs are where I'm most at home, and my terminal is almost always open. A weather app means unlocking my phone and scrolling past ads. A command means switching to a window I already have open and typing three letters. So I built `sun`: one command that tells me what the sky is doing now and what it will do through the day, with the rainy hours in red so I can answer the morning text in seconds.

## Install

You need [Go](https://go.dev/dl/) and a free API key from [weatherapi.com](https://www.weatherapi.com/).

```bash
git clone https://github.com/e-for-eshaan/weather-cli.git sun
cd sun
go mod tidy
```

Create a `.env` file in the `sun` folder with your key:

```
WEATHER_API_KEY=<API_KEY>
```

Build it and put it on your `PATH`:

```bash
make build
```

This builds the `sun` binary and moves it to `/usr/local/bin` (it asks for your password because of `sudo`). Without `make`, run `go build && sudo mv sun /usr/local/bin`.

`sun` reads `.env` from the folder you run it in, so run it from the `sun` folder. Using a terminal tab that stays open in that folder works well.

## Usage

```bash
sun [location] [skip-hours] [days]
```

| Argument | Default | What it does |
| --- | --- | --- |
| `location` | `Gurgaon` | Any city or place weatherapi.com understands. Shortcuts: `ggn` for Gurgaon, `del` or `rhni` for Rohini (Delhi). |
| `skip-hours` | `6` | Show one row every N hours. `1` shows every hour. |
| `days` | `1` | How many days of forecast to show. |

```bash
sun              # Gurgaon today, every 6 hours
sun ggn 1        # Gurgaon today, every hour: the morning-text answer
sun london 6     # London today, every 6 hours
sun london 3 7   # London for 7 days, every 3 hours
```

## How it works

1. `sun` reads the arguments and fills in the defaults above.
2. It loads `WEATHER_API_KEY` from `.env` and calls the weatherapi.com forecast endpoint for that place and number of days.
3. It prints the place, the current temperature and the current condition in cyan.
4. For each day it prints the date in yellow, then one row per hour, skipping by `skip-hours`:

   ```
   Time: 09:00, Temp: 24°C, Rain: 62, Condition: Patchy rain nearby
   ```

   `Rain` is the chance of rain in percent. A row is **red** when that chance is above 10%, and **green** otherwise. The red rows are the "sunny, but be careful" part of the answer.

All of it is one file, `main.go`. It uses [fatih/color](https://github.com/fatih/color) for the colours and [joho/godotenv](https://github.com/joho/godotenv) to read the key.
