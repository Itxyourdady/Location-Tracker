# Location-Tracker
Location Tracker By Hashmi's 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Real-Time Location Tracker</title>
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      text-align: center;
    }
    h2 {
      margin: 10px 0;
      color: #333;
    }
    #map {
      height: 90vh;
      width: 100%;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
    }
    .status {
      margin: 10px;
      font-size: 1.1rem;
      color: #444;
    }
  </style>
</head>
<body>
  <h2>📍 Real-Time Location Tracker</h2>
  <p class="status">Waiting for location permission...</p>
  <div id="map"></div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const statusEl = document.querySelector('.status');
    const map = L.map('map').setView([0, 0], 2);

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    let marker;

    function updateMap(lat, lon) {
      if (!marker) {
        marker = L.marker([lat, lon]).addTo(map);
        map.setView([lat, lon], 15);
      } else {
        marker.setLatLng([lat, lon]);
      }
    }

    function success(position) {
      const lat = position.coords.latitude;
      const lon = position.coords.longitude;
      statusEl.textContent = `Your location: ${lat.toFixed(5)}, ${lon.toFixed(5)}`;
      updateMap(lat, lon);
    }

    function error(err) {
      statusEl.textContent = 'Error getting location: ' + err.message;
    }

    if (navigator.geolocation) {
      navigator.geolocation.watchPosition(success, error, {
        enableHighAccuracy: true,
        maximumAge: 0
      });
    } else {
      statusEl.textContent = 'Geolocation is not supported by your browser.';
    }
  </script>
</body>
</html>
