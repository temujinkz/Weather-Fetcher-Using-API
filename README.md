# Weather Fetcher

A command-line app that prints the current weather for any city using the [OpenWeatherMap](https://openweathermap.org/current) Current Weather API: temperature, humidity, conditions and wind speed.

```
$ python main.py
Enter city name: London
Weather in London:
Temperature: ...°C
Humidity: ...%
Condition: ...
Wind Speed: ... m/s
```

## Setup

1. Get a free API key at [openweathermap.org](https://home.openweathermap.org/api_keys).
2. Install dependencies and add your key:

```bash
pip install -r requirements.txt
cp .env.example .env   # then put your key in .env
python main.py
```

The key is read from `.env` with `python-dotenv` and is never committed (`.env` is gitignored).

## Notes

- Requests go over HTTPS with a 10 second timeout.
- An unknown city prints the API's error message instead of crashing.
