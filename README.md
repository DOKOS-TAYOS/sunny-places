> [!IMPORTANT]
> **Frozen / unmaintained repository.**
> This project is no longer maintained and is kept online only for its existing Streamlit deployment.

# Sunny Places

Sunny Places is a bilingual `Streamlit` app that helps people find nearby sunny spots where they can relax. It starts centered on Bilbao, lets you search anywhere in the world, and combines solar geometry, Open-Meteo weather data, and local terrain to estimate how pleasant the sun should feel around you.

The repository itself is licensed under the [MIT License](LICENSE). Third-party software and service terms are summarized in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

## Features

- Dark-mode UI from the first load.
- Spanish and English UI with an in-app toggle.
- Worldwide place search.
- Date and local-time controls.
- Nearby solar heatmap with low opacity so the basemap stays readable.
- Clickable heatmap cells with coordinates and score details.
- Ranked lists of the most and least sunny nearby places.
- Fallback to computed sample points when named places are scarce.

## How It Works

The V1 focuses on being useful rather than pretending to model every building shadow:

- Solar position is calculated locally for the selected place, date, and time.
- Real atmospheric conditions come from `Open-Meteo`.
- Nearby terrain orientation is inferred from sampled elevations, which adds meaningful variation across hillsides and slopes.
- Real nearby places are pulled from OpenStreetMap services and scored from the nearest sampled terrain point.

This means the app is especially helpful for identifying sunny slopes, parks, viewpoints, and open spots, while keeping the project lightweight enough for `Streamlit Community Cloud`.

## Run Locally

Install Git and Python 3.12 or newer. An Internet connection is needed for installation and for live map, weather and place data.

### User installation

On Windows (PowerShell)

```powershell
git clone https://github.com/DOKOS-TAYOS/sunny-places.git
Set-Location sunny-places
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

On Linux or macOS (Bash)

```bash
git clone https://github.com/DOKOS-TAYOS/sunny-places.git
cd sunny-places
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Use the equivalent Python executable if you have a newer supported version. Open the local URL printed by Streamlit in your browser. Press Ctrl+C in the terminal to stop the server. Activate the environment again before starting it in a new terminal.

### Development installation

After creating and activating the environment above, install the editable package and development tools from the repository directory.

```powershell
python -m pip install -e ".[dev]"
python -m pytest
```

```bash
python -m pip install -e '.[dev]'
python -m pytest
```

### Example

Search for **Parque del Retiro, Madrid**, choose a date and local time, and inspect the map and ranked places. Scores are estimates based on weather and terrain; building and tree shadows are not modeled precisely.

## Deploy on Streamlit Community Cloud

This repository is ready to deploy as a public app on `Streamlit Community Cloud`.

Recommended deployment settings:

1. Use `app.py` as the entrypoint.
2. Let Community Cloud install dependencies from [requirements.txt](requirements.txt).
3. Use the same Python major/minor version you develop with locally when possible.

Official Streamlit deployment docs:

- [Community Cloud overview](https://docs.streamlit.io/deploy/streamlit-community-cloud)
- [App dependencies](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/app-dependencies)

## Quality Checks

Before finishing Python work in this repo, run:

```powershell
.\.venv\Scripts\ruff.exe check . --fix
.\.venv\Scripts\ruff.exe format .
.\.venv\Scripts\pytest.exe
```

If `pyright` is later added to the project, run it before pushing as well.

## Security Checks

The repo includes GitHub workflows for CI, `pip-audit`, and dependency review. Dependabot is configured for Python dependencies and GitHub Actions. CodeQL should use GitHub's default setup if it is enabled in the repository settings.

For `Streamlit Community Cloud`, keep secrets out of the repo. Local secrets belong in `.streamlit/secrets.toml`, which is ignored by Git. Cloud secrets should be configured in the Streamlit app settings, not committed to code.

## Project Structure

```text
app.py
src/sunny_places/
tests/
.streamlit/config.toml
```

Key modules:

- `i18n.py`: Spanish/English strings.
- `theme.py`: dark theme styling.
- `sampling.py`: local sampling grid and terrain metrics.
- `solar.py`: solar position and sun score.
- `weather.py`: Open-Meteo adapters.
- `geocoding.py`: place search and nearby named places.
- `map_folium.py`: Folium map rendering and interactive overlays.

## Licensing and External Services

The project code is under the [MIT License](LICENSE). The live app depends on third-party data/services with their own rules; see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

- `Open-Meteo`: free API terms are the main commercial caution. Weather data requires [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution ([Open-Meteo](https://open-meteo.com); [terms](https://open-meteo.com/en/terms)).
- `Copernicus DEM GLO-90`: elevation samples come from the Open-Meteo Elevation API, which uses Copernicus DEM GLO-90. Credit the [Copernicus programme](https://www.copernicus.eu/) (European Union and ESA) alongside Open-Meteo ([Elevation API](https://open-meteo.com/en/docs/elevation-api); DOI [10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)).
- `OpenStreetMap / Nominatim / Overpass`: attribution is required, public infrastructure use must stay moderate, and OSM data is under [ODbL](https://opendatacommons.org/licenses/odbl/) ([copyright](https://www.openstreetmap.org/copyright)).
- Basemap tiles: the app uses Folium's built-in OpenStreetMap tiles with visible OSM attribution. Keep usage moderate per the [OSM tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

Optional citation metadata: [CITATION.cff](CITATION.cff).

## Deployment Notes

- The app is designed for `Streamlit Community Cloud`.
- No paid APIs are required for the first version.
- Public external services should be used politely and may impose rate limits.

## Limitations

- V1 does not model exact shadows from buildings or trees.
- Nearby-place quality depends on available OpenStreetMap data.
- Weather quality depends on Open-Meteo coverage and model resolution.
