# Reverse DNS map of IPv4

[Explore the map](https://reversedns.space/) · [Read the illustrated guide](https://reversedns.space/guide.html)

The map arranges all 4,294,967,296 possible IPv4 addresses in a 65,536 × 65,536 square using Morton order. Colors come from the domains in a snapshot of reverse DNS records. Zoom in and select a pixel to see the address and any recorded hostname.

[![Reverse DNS map of IPv4 showing blocks of color by domain](social/map.jpg)](https://reversedns.space/)

## Run locally

Run `python3 -m http.server` in the repository root and open [localhost:8000](http://localhost:8000/). The repository includes the map tiles. The interactive map loads Leaflet from a CDN and requests the selected address’s hostname from ClickHouse. The guide works without JavaScript.
