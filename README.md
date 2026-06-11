# TCP Packet Analyzer

A real-time TCP packet analyzer with geolocation tracking. Capture and inspect network packets, visualize traffic data, and map IP addresses to geographic locations.

![Demo](demo.png)

## Features

- **Live Packet Capture** — Capture TCP/IP packets in real time using Scapy
- **Packet Inspection** — View detailed packet information including source/destination IPs, ports, and protocols
- **IP Geolocation** — Map IP addresses to cities and coordinates using IP2Location
- **Interactive Frontend** — Clean web UI to visualize and filter captured traffic
- **REST API** — Flask backend exposing packet data via API endpoints

## Tech Stack

**Backend**
- Python 3.10
- Flask + Flask-CORS
- Scapy (packet capture)
- IP2Location (geolocation)
- aiohttp

**Frontend**
- React (in the `frot/` directory)

## Project Structure

```
Tcp-Packet-analyzer-main/
├── demo.png                    # Project screenshot
├── backend stuff/
│   ├── app.py                  # Flask API server
│   ├── ip_to_geolocation.py    # IP geolocation helper
│   └── Lib/site-packages/      # Python dependencies
└── frot/                       # React frontend
```

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js & npm
- Npcap or WinPcap (Windows) / libpcap (Linux/macOS) for packet capture
- IP2Location database file: `IP2LOCATION-LITE-DB5.IPV6.BIN`

### Backend Setup

```bash
cd "backend stuff"
pip install flask flask-cors scapy IP2Location aiohttp requests
python app.py
```

> **Note:** Packet capture requires administrator/root privileges.
> Run with `sudo python app.py` on Linux/macOS.

### Frontend Setup

```bash
cd frot
npm install
npm start
```

The app will be available at `http://localhost:3000`.

## Usage

1. Start the Flask backend (with admin privileges)
2. Start the React frontend
3. Select a network interface to begin capturing packets
4. View live packet data, filter by protocol or IP, and explore geolocation on the map

## Geolocation Database

This project uses the [IP2Location LITE](https://lite.ip2location.com/) database. Download the free `IP2LOCATION-LITE-DB5.IPV6.BIN` file and place it in the `backend stuff/` directory before running.



This project is open source. Feel free to use and modify it.
