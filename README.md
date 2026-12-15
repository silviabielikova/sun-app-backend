# Sun App Backend

Docker Compose stack running a local Overpass API (OpenStreetMap) and the Shadow Server.

## Setup

1. **Add OpenStreetMap data:**
   Download a regional extract from [Geofabrik](https://geofabrik.de), clip it to your city polygon using `osmium`, and place the `.osm.bz2` file at:
   ```text
   overpass/data/brno.osm.bz2
   ```

2. **Set up Shadow Server:**
   Clone `shadow-server` into `./shadow-server` and follow [shadow-server/README.md](shadow-server/README.md) for DSM preparation, configuration, and daily shadow precomputation.

3. **Start the stack:**
   ```bash
   docker compose up -d --build
   ```
   - **Overpass API:** `http://localhost:12345/api/interpreter`
   - **Shadow Server API docs:** `http://localhost:8000/docs`

## License

Licensed under [GPL-3.0](LICENSE). OpenStreetMap data is licensed under [ODbL](https://openstreetmap.org).
