# Repository Guidelines

## Project Structure & Module Organization

This is the GraphHopper Java routing engine. `core/` holds graph and routing logic, `web/` exposes HTTP endpoints, and `web-api/` contains request and response models. Tests live in each module's `src/test/java/`. The parent directory contains the India OSM Compose integration and `routing_api/` preference API.

## Build, Test, and Development Commands

Use Java 25 and Maven. From this directory, `mvn -pl web -am package` builds the web server. From the parent directory, `docker compose build graphhopper` builds its container and `docker compose up -d` starts truck routing against `data/india-latest.osm.pbf`. The first start creates a persistent graph in `data/graphhopper/india-truck/`.

## Coding Style & Naming Conventions

Follow the surrounding Java style: four-space indentation, `UpperCamelCase` classes, `lowerCamelCase` methods, and packages under `com.graphhopper`. Use two spaces for YAML indentation. Keep new routing profiles in `config-india.yml` and avoid hardcoded paths outside the container.

## Truck Route Response Contract

The parent `routing_api/server.py` sends `profile: truck` and requests GraphHopper's `max_speed` and `average_speed` path details. Preserve `speed_limits_kmh` and `segment_speeds_kmh` in route responses as `[from_geometry_index, to_geometry_index, value_kmh]`; an unmapped speed limit is `null`. `average_speed_kmh` is the whole-route estimate: `distance_m * 3600 / duration_ms`. Return it from both route and distance APIs. GraphHopper uses road speeds, mapped limits, and the configured truck maximum speed for travel time; the fuel estimate uses whole-route average speed.

Instruction `sign` is a maneuver code, not a speed limit. Keep the readable `maneuver` field aligned with GraphHopper's `Instruction` constants: negative `-3/-2/-1` mean sharp/normal/slight left, `0` continue, positive `1/2/3` slight/normal/sharp right, `4` arrive, `5` via point, `6` enter roundabout, `-6` exit roundabout, `-7/7` keep left/right, `-8/8` U-turn left/right, and `9` ferry. The instruction `text` remains the driving direction shown to users.

## Testing Guidelines

The Java modules use JUnit. Name tests `*Test.java` in the matching module and package; run `mvn -pl web -am test`. For Compose integration, check `/api/routing/health`, then send requests to `/api/routing/routes` and `/api/routing/distance` through port 9002.

## Commit & Pull Request Guidelines

Use short, imperative commit subjects, such as `Add India driving profile`. Pull requests should explain the routing behavior, link relevant issues, and list build and API checks performed. Include screenshots for map UI changes.
