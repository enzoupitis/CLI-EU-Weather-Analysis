# EU Weather Analysis CLI

A C++ command-line application that turns 40 years of hourly temperature data for 28 European countries into
yearly candlestick tables, colour-coded terminal charts and short-term forecasts.

It loads and parses the full dataset (~350,000 hourly rows, 1980–2019) in about a second, then lets you explore
any country and any range of years from an interactive menu.

## Features

- **Candlestick tables**: yearly open, high, low and close temperatures for a country, for all years or a range you choose
- **Terminal charts**: colour-coded candlestick plots drawn with ANSI escape codes, paginated 10 years at a time
- **Forecasts**: projects future yearly temperatures with an exponential moving average, shown as a table or a chart
- **Input validation**: every menu choice, country code and year range is checked, with a clear message and a retry on bad input

## Build and run

You need a C++17 compiler (GCC or Clang). Built and tested with GCC 13 on Linux.

```bash
git clone https://github.com/enzoupitis/CLI-EU-Weather-Analysis.git
cd CLI-EU-Weather-Analysis
g++ -std=c++17 -O2 -o weatherapp *.cpp
./weatherapp
```

Run it from the repository folder: the app reads `dataset1980-2019.csv` from the current directory.

## Usage

```
1: Print Candlestick Data as Table
2: Plot CandleStick Data
3: Weather Predictions
4: Help
5: Exit
```

Pick an option, then a country by its number (1–28), then either the whole period or a start and end year.

### Table: France, 2015–2019

```
+-----------+-----------+-----------+-----------+-----------+
| Year      | Open      | High      | Low       | Close     |
+-----------+-----------+-----------+-----------+-----------+
| 2015      | 11.887    | 31.882    | -4.089    | 11.694    |
+-----------+-----------+-----------+-----------+-----------+
| 2016      | 11.694    | 31.917    | -2.809    | 11.275    |
+-----------+-----------+-----------+-----------+-----------+
| 2017      | 11.275    | 31.616    | -6.280    | 11.655    |
+-----------+-----------+-----------+-----------+-----------+
| 2018      | 11.655    | 32.179    | -8.106    | 12.149    |
+-----------+-----------+-----------+-----------+-----------+
| 2019      | 12.149    | 36.465    | -2.558    | 11.987    |
+-----------+-----------+-----------+-----------+-----------+
```

### Chart: France, 2010–2019

In the terminal the bodies are coloured: blue at the opening level, red at the closing level, and green `[=]`
when both fall in the same row.

```
  36.5 |                                                                                    ||
  34.1 |                                                                                    ||
  31.8 |            ||       ||                         ||       ||                ||       ||
  29.4 |   ||       ||       ||       ||       ||       ||       ||       ||       ||       ||
   ...
  13.0 |   ||       ||       ||       ||       ||       ||       ||       ||       ||       ||
  10.6 | [----]   [----]   [====]   [----]   [----]   [====]   [====]   [====]   [====]   [====]
   8.3 | [----]   [----]     ||     [----]   [----]     ||       ||       ||       ||       ||
   5.9 |   ||       ||       ||       ||       ||       ||       ||       ||       ||       ||
   ...
  -8.2 |   ||                ||                                           ||       ||
 -10.6 |                     ||
       +------------------------------------------------------------------------------------------
          2010     2011     2012     2013     2014     2015     2016     2017     2018     2019
Legend: [=] Same Open and Close  [-] Open [-] Close
Page 1 of 1
Press 'n' for next page, 'p' for previous page, 'q' to quit:
```

### Forecast: France, next 3 years

```
+-----------+-----------+-----------+-----------+-----------+
| Year      | Open      | High      | Low       | Close     |
+-----------+-----------+-----------+-----------+-----------+
| 2020      | 11.029    | 31.549    | -5.841    | 11.076    |
+-----------+-----------+-----------+-----------+-----------+
| 2021      | 11.076    | 31.789    | -5.681    | 11.120    |
+-----------+-----------+-----------+-----------+-----------+
| 2022      | 11.120    | 32.017    | -5.529    | 11.163    |
+-----------+-----------+-----------+-----------+-----------+
```

## How it works

**Candlesticks.** The hourly readings are grouped by year. For each year:

| Value | Meaning |
| --- | --- |
| Open | The previous year's mean temperature (for the first year in the data, its own mean) |
| High | The highest hourly reading of the year |
| Low | The lowest hourly reading of the year |
| Close | The year's mean temperature |

When you filter to a range of years, the year before the range is also computed, so the first year's open value is correct.

**Forecast.** The app runs an exponential moving average over the yearly high, low and close values, with smoothing
factor α = 2 / (N + 1), where N is the number of years of data. Each forecast year blends the latest observed year
with the running average, and its open value is the previous forecast year's close.

## Project structure

| File | What it does |
| --- | --- |
| `main.cpp` | Entry point: creates the app and starts the menu loop |
| `WeatherApp.h/.cpp` | Menu, user input and validation, table printing, chart drawing and pagination |
| `WeatherData.h/.cpp` | Holds the dataset; groups readings by country and year, computes candlesticks, filters year ranges, forecasts |
| `CSVReader.h/.cpp` | Reads and tokenises the CSV file, with a loading bar |
| `Candlestick.h/.cpp` | One year's open, high, low and close values |
| `dataset1980-2019.csv` | Hourly temperatures in °C, 1980–2019: one timestamp column and one column per country |

## Data

28 countries: AT, BE, BG, CH, CZ, DE, DK, EE, ES, FI, FR, GB, GR, HR, HU, IE, IT, LT, LU, LV, NL, NO, PL, PT, RO,
SE, SI, SK. Each row is one UTC hour, with one temperature column per country.

## Credits

Written in December 2025 for the Object-Oriented Programming module of the BSc Computer Science at Goldsmiths,
University of London. The CSV reader and the menu loop are adapted from the course's example application
(MerkelMain).
