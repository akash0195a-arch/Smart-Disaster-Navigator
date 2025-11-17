# Smart-Disaster-Navigator
 <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>SafeRoute — Smart Disaster Navigation</title>

  <!-- Leaflet CSS & Routing Machine CSS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet-routing-machine/dist/leaflet-routing-machine.css" />

  <style>
    :root{
      --primary: #0077FF;
      --safe: #00C853;
      --danger: #FF3D00;
      --bg: #F5F7FA;
      --card: #ffffff;
      font-family: "Inter", Arial, sans-serif;
    }
    body { margin:0; background:var(--bg); color:#111; }
    header { padding:12px 16px; background:var(--primary); color:#fff; display:flex; align-items:center; gap:12px; }
    header h1 { margin:0; font-size:18px; }
    .layout { display:grid; grid-template-columns: 340px 1fr; height: calc(100vh - 56px); }
    .sidebar { padding:14px; overflow:auto; background:#f8fbff; border-right:1px solid #e7eefb; }
    .card { background:var(--card); padding:12px; border-radius:10px; box-shadow: 0 6px 18px rgba(0,0,0,0.04); margin-bottom:12px; }
    label { display:block; font-weight:600; margin-bottom:6px; font-size:13px; }
    input[type="text"] { width:100%; padding:10px; border-radius:8px; border:1px solid #e0e6ef; margin-bottom:8px; }
    button { padding:10px 12px; border-radius:8px; border:none; font-weight:700; cursor:pointer; }
    .btn-primary { background:var(--primary); color:#fff; width:100%; margin-bottom:8px; }
    .btn-danger { background:var(--danger); color:#fff; width:100%; margin-bottom:8px; }
    .small { font-size:13px; color:#444; }
    #map { width:100%; height:100%; }
    .info-row { display:flex; gap:8px; justify-content:space-between; align-items:center; }
    .status { padding:8px 10px; border-radius:8px; display:inline-block; font-weight:700; }
    .status.safe { background:#E8FDF0; color:var(--safe); }
    .status.warn { background:#FFF6E6; color:#F39C12; }
    .status.danger { background:#FFECEA; color:var(--danger); }
    .footer-note { font-size:12px; color:#666; margin-top:6px; }
    .contacts p { margin:6px 0; font-weight:600; }
    .guide-list p { margin:6px 0; line-height:1.3; }
    a.link { color:var(--primary); text-decoration:none; font-weight:700; }
  </style>
</head>
<body>

  <header>
    <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='30' height='30'><circle cx='15' cy='15' r='14' fill='%230077FF'/><text x='50%' y='55%' font-size='14' font-family='Arial' fill='white' text-anchor='middle' dominant-baseline='middle'>SR</text></svg>" alt="logo" style="width:36px;height:36px;border-radius:8px;">
    <div>
      <h1>SafeRoute</h1>
      <div style="font-size:12px; opacity:0.9">Smart Disaster Navigation — Demo</div>
    </div>
  </header>

  <div class="layout">
    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="card">
        <label>From (lat,lng)</label>
        <input id="startInput" type="text" value="31.2553,75.7051" />
        <label>To (lat,lng)</label>
        <input id="endInput" type="text" value="31.3260,75.5762" />
        <button class="btn-primary" id="routeBtn">Generate Safe Route</button>
        <button id="locBtn" class="btn-primary" style="background:#0069e6">Use My Current Location</button>
        <button id="shareBtn" class="btn-primary" style="background:#2e7d32">Share My Live Location</button>
        <button id="sosBtn" class="btn-danger">SOS — Show Emergency Contacts</button>
      </div>

      <div class="card">
        <div class="info-row">
          <div><strong>Weather</strong></div>
          <div id="alertStatus" class="status safe">Loading...</div>
        </div>
        <div id="weatherBox" class="small" style="margin-top:8px">Fetching weather...</div>
        <div class="footer-note">Weather source: open-meteo.com (free)</div>
      </div>

      <div class="card">
        <strong>Survival Guide</strong>
        <div class="guide-list">
          <p><strong>Flood:</strong> Move to higher ground. Avoid driving through water.</p>
          <p><strong>Earthquake:</strong> Drop, Cover, Hold. Stay away from glass and walls.</p>
          <p><strong>Fire:</strong> Stay low, avoid smoke; exit quickly; call emergency services.</p>
          <p><strong>Cyclone:</strong> Secure loose objects; stay indoors; follow official instructions.</p>
        </div>
      </div>

      <div class="card contacts" id="contactsCard" style="display:none">
        <strong>Emergency Contacts</strong>
        <p>Police: 100</p>
        <p>Ambulance: 102</p>
        <p>Fire: 101</p>
        <p class="small">Share the link with rescuers or family.</p>
      </div>

      <div class="card">
        <strong>Demo Hazard Zones</strong>
        <p class="small">Red = danger zone (avoid). Orange = caution. These are static demo zones to show hazard overlays.</p>
        <div style="margin-top:8px">
          <div style="height:8px;background:#FFECEA;border-radius:4px;margin-bottom:6px"></div>
          <div style="height:8px;background:#FFF6E6;border-radius:4px;margin-bottom:6px"></div>
          <div style="height:8px;background:#E8FDF0;border-radius:4px"></div>
        </div>
      </div>

      <div class="card">
        <small>Tip: You can edit the lat,lng fields with any coordinates (format: lat,lng) and click <strong>Generate Safe Route</strong></small>
        <div style="margin-top:8px"><a class="link" href="#" id="demoReset">Reset to demo route</a></div>
      </div>
    </aside>

    <!-- MAP -->
    <main id="map"></main>
  </div>

  <!-- Leaflet & Routing Machine JS -->
  <script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
  <script src="https://unpkg.com/leaflet-routing-machine/dist/leaflet-routing-machine.js"></script>

  <script>
    // ---------- MAP INIT ----------
    const map = L.map('map').setView([31.2553, 75.7051], 12);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19 }).addTo(map);

    // Layers for hazard zones
    const dangerLayer = L.layerGroup().addTo(map);
    const cautionLayer = L.layerGroup().addTo(map);
    const safeLayer = L.layerGroup().addTo(map);

    // Demo hazard circles (static)
    const demoZones = () => {
      dangerLayer.clearLayers(); cautionLayer.clearLayers(); safeLayer.clearLayers();
      L.circle([31.27,75.68], { radius: 1800, color: '#FF3D00', fillColor: '#FFECEA', fillOpacity:0.35 }).addTo(dangerLayer);
      L.circle([31.305,75.62], { radius: 1400, color: '#F39C12', fillColor: '#FFF6E6', fillOpacity:0.3 }).addTo(cautionLayer);
      L.circle([31.24,75.72], { radius: 900, color: '#00C853', fillColor:'#E8FDF0', fillOpacity:0.2 }).addTo(safeLayer);
    };
    demoZones();

    // Routing control (create variable to manage later)
    let routingControl = null;
    function addRoute(startLat, startLng, endLat, endLng) {
      // remove previous
      if (routingControl) {
        map.removeControl(routingControl);
        routingControl = null;
      }

      routingControl = L.Routing.control({
        waypoints: [
          L.latLng(startLat, startLng),
          L.latLng(endLat, endLng)
        ],
        routeWhileDragging: true,
        showAlternatives: false,
        draggableWaypoints: true,
        fitSelectedRoute: true,
        lineOptions: { styles: [{ color: '#0077FF', weight: 5 }] }
      }).addTo(map);
    }

    // Set default demo route
    addRoute(31.2553, 75.7051, 31.3260, 75.5762);

    // ---------- UTILITIES ----------
    function parseLatLng(text) {
      if (!text) return null;
      const parts = text.split(',').map(s=>s.trim());
      if (parts.length !== 2) return null;
      const lat = parseFloat(parts[0]), lng = parseFloat(parts[1]);
      if (isNaN(lat) || isNaN(lng)) return null;
      return { lat, lng };
    }

    // ---------- UI HOOKS ----------
    const startInput = document.getElementById('startInput');
    const endInput = document.getElementById('endInput');
    const routeBtn = document.getElementById('routeBtn');
    const locBtn = document.getElementById('locBtn');
    const shareBtn = document.getElementById('shareBtn');
    const sosBtn = document.getElementById('sosBtn');
    const contactsCard = document.getElementById('contactsCard');
    const demoReset = document.getElementById('demoReset');

    routeBtn.onclick = () => {
      const s = parseLatLng(startInput.value);
      const e = parseLatLng(endInput.value);
      if (!s || !e) { alert('Please use format: lat,lng (example: 31.2553,75.7051)'); return; }
      addRoute(s.lat, s.lng, e.lat, e.lng);
    };

    demoReset.onclick = (ev) => {
      ev.preventDefault();
      startInput.value = "31.2553,75.7051";
      endInput.value   = "31.3260,75.5762";
      addRoute(31.2553,75.7051,31.3260,75.5762);
    };

    locBtn.onclick = () => {
      if (!navigator.geolocation) { alert('Geolocation not supported'); return; }
      navigator.geolocation.getCurrentPosition(pos => {
        const lat = pos.coords.latitude, lng = pos.coords.longitude;
        startInput.value = lat.toFixed(6) + ',' + lng.toFixed(6);
        map.setView([lat,lng], 13);
      }, err => { alert('Location denied or unavailable'); });
    };

    shareBtn.onclick = () => {
      if (!navigator.geolocation) { alert('Geolocation not supported'); return; }
      navigator.geolocation.getCurrentPosition(pos => {
        const url = 'https://maps.google.com/?q=' + pos.coords.latitude + ',' + pos.coords.longitude;
        // Try Web Share API
        if (navigator.share) {
          navigator.share({ title:'My Live Location', text:'I am here', url }).catch(()=>{ prompt('Copy this link', url); });
        } else {
          prompt('Copy your location link', url);
        }
      }, err => { alert('Location denied or unavailable'); });
    };

    sosBtn.onclick = () => {
      contactsCard.style.display = contactsCard.style.display === 'none' ? 'block' : 'none';
      contactsCard.scrollIntoView({behavior:'smooth'});
    };

    // ---------- WEATHER ALERT (open-meteo) ----------
    const weatherBox = document.getElementById('weatherBox');
    const alertStatus = document.getElementById('alertStatus');

    // Use midpoint between start & end for weather fetch (approx)
    function fetchWeatherForDemo() {
      // pick current center of map
      const center = map.getCenter();
      const lat = center.lat.toFixed(4);
      const lon = center.lng.toFixed(4);
      const url = `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true&hourly=rain,relativehumidity_2m,windspeed_10m`;
      fetch(url).then(r=>r.json()).then(data=>{
        if (!data.current_weather) { weatherBox.innerText = 'Weather unavailable'; return; }
        const cw = data.current_weather;
        const temp = cw.temperature;
        const wind = cw.windspeed;
        // open-meteo doesn't give rain in current_weather; check hourly rain if needed
        weatherBox.innerHTML = `<div>Temp: <strong>${temp} °C</strong></div>
                                <div>Wind: <strong>${wind} km/h</strong></div>
                                <div class="small">Center: ${lat}, ${lon}</div>`;
        // Simple alert logic
        if (wind > 30) {
          alertStatus.innerText = '⚠️ High Winds';
          alertStatus.className = 'status danger';
        } else {
          alertStatus.innerText = '🟢 Safe';
          alertStatus.className = 'status safe';
        }
      }).catch(e=>{
        weatherBox.innerText = 'Weather API error';
        alertStatus.innerText = 'Loading...';
      });
    }

    // fetch on load and every 3 minutes (demo)
    fetchWeatherForDemo();
    setInterval(fetchWeatherForDemo, 180000);

    // ---------- BONUS: mark start & end markers when routingControl is ready ----------
    // the routing library creates its own markers; but we add an always-visible start/end small markers too
    let demoStartMarker = L.marker([31.2553,75.7051]).addTo(map).bindPopup('Start (demo)').openPopup();
    let demoEndMarker = L.marker([31.3260,75.5762]).addTo(map).bindPopup('End (demo)');

    // Update demo markers when route generated
    function updateDemoMarkers(slat, slng, elat, elng) {
      demoStartMarker.setLatLng([slat, slng]);
      demoEndMarker.setLatLng([elat, elng]);
    }

    // Hook into routing control changes (listen for routeset)
    map.on('layeradd', ()=>{ /* no-op placeholder */ });

    // When generating route via button, call updateDemoMarkers
    const originalAddRoute = addRoute;
    addRoute = function(slat, slng, elat, elng){
      updateDemoMarkers(slat, slng, elat, elng);
      originalAddRoute(slat, slng, elat, elng);
    };

    // Ensure demo markers visible
    demoEndMarker.addTo(map);
    demoStartMarker.addTo(map);

    // Resize fix for some browsers
    setTimeout(()=>{ map.invalidateSize(); }, 400);

    // End of script
  </script>
</body>
</html>
