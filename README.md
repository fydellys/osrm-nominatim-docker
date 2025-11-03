
# 🗺️ OSRM & Nominatim Deployment

This project uses Docker Compose to deploy the Open Source Routing Machine (OSRM) and Nominatim.

## 📚 Overview

### What is OSRM?

The **Open Source Routing Machine (OSRM)** is a high-performance routing engine designed to find the shortest or fastest paths in a road network.

* **Functionality:** Provides **Routing** (navigation from A to B), **Nearest** (find the closest road segment), **Table** (calculate a travel time matrix between multiple points), and **Match** (align GPS traces to the road network).
* **Deployment:** Your configuration processes road network data and serves fast routing queries via port `5000`.

### What is Nominatim?

**Nominatim** is a tool for searching OpenStreetMap data by name and address (Geocoding) and for converting coordinates back to addresses (Reverse Geocoding).

* **Functionality:** Translates human-readable addresses (e.g., "Avenida Paulista, São Paulo") to geographic coordinates (latitude/longitude) and vice versa.
* **Deployment:** Your configuration uses the `mediagis/nominatim` image to process map data and serve geocoding queries via port `8080`.

## 🚀 Quick Start Guide

This guide assumes you have Docker and Docker Compose installed on your system.

### **Prerequisites**

Your `docker-compose.yml` file should be configured to use persistent local volumes within the `data/` folder.

### **Step 1: Download Map Data**

Download the latest PBF file into the `./data` folder or to check other locations visit https://download.geofabrik.de/

```bash
# Example: Download Brazil PBF file (~1.8 GB)
wget https://download.geofabrik.de/south-america/brazil-latest.osm.pbf -P data/
```

### **Step 2: Start OSRM**
Start OSRM first. The initial process (extraction, partition, customization) will consume CPU and RAM resources and generate the `.osrm` files within the `./data` folder. Start the service individually to save initial machine resources.

```bash
docker-compose up -d osrm
```

**Access:** After processing completion and the endpoint becomes available, the Routing API will be accessible at: `http://your_ip:5000`.

### **Step 3: Start Nominatim**
Start Nominatim next. 
**Attention:** The initial import data into the Nominatim database is very intensive and may take several hours.

```bash
docker-compose up -d nominatim
```

**Access:** After import completion and the service is running, the Geocoding API will be accessible at: `http://your_ip:8080/search.php?q=ADDRESS`

- All API possibilities can be consulted in the documentation at https://nominatim.org/release-docs/latest/api/Search/

### **Monitoring**

To monitor the import progress:

```bash
docker logs -f osrm
```
```bash
docker logs -f nominatim
```

### **Data Persistence**
All processed data and the Nominatim PostgreSQL database are stored in persistent local folders within the `./data` directory:

- Processed OSRM Files: Within `./data/`
- Nominatim Database: Within `./data/nominatim-db-volume/`

This structure ensures you can backup all your map data by simply copying the data folder.

### **References**

https://github.com/Project-OSRM/osrm-backend
https://github.com/mediagis/nominatim-docker
https://nominatim.org/release-docs/latest/api/Overview/
https://download.geofabrik.de/
