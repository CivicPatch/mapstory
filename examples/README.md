# Examples

## layers.html

Three map layers for one city: the city from CivicPatch's tiles, a PDF or image you upload (kept in the browser),
and generated lines (not built yet).

1. Get Delaware's tiles into this folder:

   ```sh
   cd examples
   curl -O https://cdn.civicpatch.org/maps/de.pmtiles
   ```

2. Serve the folder:

   ```sh
   python3 -m http.server 8000
   ```

3. Open http://localhost:8000/layers.html. It worked if Wilmington shows as a blue outline.
4. Upload a ward map, for example
   https://elections.delaware.gov/maps/wilm/2023/wilm-cc-overview.pdf. It worked if the map appears half see-through
   with four pins at its corners.
