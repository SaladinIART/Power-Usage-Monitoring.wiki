<html>
<body>
<h1><strong>Power Usage Monitoring Wiki</strong> ⚡</h1>
<p>Welcome to the <strong>Power Usage Monitoring Wiki</strong>! 📊<br>
This repository is dedicated to building a scalable, efficient, and real-time power monitoring system using Raspberry Pi, RabbitMQ, MySQL, and Grafana. Follow along to get started!</p>
<hr>

<h2><strong>Features at a Glance</strong> 🌟</h2>
<ul>
  <li><strong>⏱️ Real-Time Monitoring</strong>: Live power consumption data from RX380 devices.</li>
  <li><strong>📊 Data Visualization</strong>: Grafana dashboards for trends and alerts.</li>
  <li><strong>📦 Data Backup</strong>: JSON/CSV local backups for redundancy.</li>
  <li><strong>⚙️ Scalable Infrastructure</strong>: Built with DevOps best practices.</li>
  <li><strong>🚀 Future-Proof</strong>: Expandable to 17+ devices.</li>
</ul>
<hr>

<h2><strong>System Overview</strong> 🛠️</h2>
<ul>
  <li><strong>Data Producers</strong>: Raspberry Pi devices collect and send data from RX380 devices.</li>
  <li><strong>Message Broker</strong>: RabbitMQ ensures reliable data transmission.</li>
  <li><strong>Database</strong>: MySQL stores structured power usage data.</li>
  <li><strong>Visualization</strong>: Grafana displays metrics and trends.</li>
</ul>
<hr>

<h2><strong>Installation Guide</strong> 🧰</h2>
<h3><strong>Prerequisites</strong></h3>
<ul>
  <li>Raspberry Pi with RX380.</li>
  <li>Pua_Server2 (8GB RAM, 512GB SSD).</li>
  <li>Python 3.x, RabbitMQ, MySQL, Grafana.</li>
</ul>

<h3><strong>Steps</strong></h3>
<ol>
  <li><strong>Install RabbitMQ</strong>: Follow the <a href="#">RabbitMQ Setup Guide</a>.</li>
  <li><strong>Install MySQL</strong>: Follow the <a href="#">MySQL Setup Guide</a>.</li>
  <li><strong>Configure Grafana</strong>: Follow the <a href="#">Grafana Setup Guide</a>.</li>
  <li><strong>Setup Raspberry Pi Scripts</strong>: Follow the <a href="#">Raspberry Pi Configuration Guide</a>.</li>
</ol>
<hr>

<h2><strong>Database Schema</strong> 📂</h2>
<h3><strong>Tables</strong></h3>
<ul>
  <li><strong>Data Readings</strong>: `anod_readings`, `p7_readings`, `p7oven_readings`, `office_readings`.</li>
  <li><strong>Error Logs</strong>: `error_logs`.</li>
  <li><strong>System Metrics</strong>: `system_metrics`.</li>
</ul>
<h3><strong>SQL Commands</strong></h3>
<p>Follow the <a href="#">SQL Schema Guide</a> to create your database structure.</p>
<hr>

<h2><strong>Python Scripts</strong> 🐍</h2>
<h3><strong>Producer Scripts</strong></h3>
<ul>
  <li>`data_producer_anod.py`</li>
  <li>`data_producer_p7.py`</li>
  <li>`data_producer_p7oven.py`</li>
  <li>`data_producer_office.py`</li>
</ul>
<h3><strong>Consumer Script</strong></h3>
<ul>
  <li>`rabbitmq_consumer.py`</li>
</ul>
<h3><strong>Support Scripts</strong></h3>
<ul>
  <li>`system_monitor.py`</li>
  <li>`wifi_check.py`</li>
  <li>`clock_sync.py`</li>
</ul>
<hr>

<h2><strong>Monitoring and Alerts</strong> 📈</h2>
<ul>
  <li>Use Grafana to visualize real-time data and metrics.</li>
  <li>Set up alerts for power surges, connectivity issues, and system performance.</li>
</ul>
<hr>

<h2><strong>Future Improvements</strong> 🚀</h2>
<ul>
  <li><strong>🔒 TLS</strong>: Secure RabbitMQ communication.</li>
  <li><strong>📦 Docker</strong>: Containerize Python scripts for portability.</li>
  <li><strong>🌐 Scalability</strong>: Expand system to 17+ devices.</li>
</ul>
<hr>

<h2><strong>Contributing</strong> 🤝</h2>
<h3><strong>Step 1: Fork this repository</strong></h3>
<pre>
git fork https://github.com/your-username/Power-Usage-Monitoring.git
</pre>
<h3><strong>Step 2: Clone your fork</strong></h3>
<pre>
git clone https://github.com/your-username/Power-Usage-Monitoring.git
</pre>
<h3><strong>Step 3: Create a feature branch</strong></h3>
<pre>
git checkout -b feature-name
</pre>
<h3><strong>Step 4: Make your changes and commit</strong></h3>
<pre>
git commit -m "Add your changes here"
</pre>
<hr>

<h2><strong>Contact</strong> 📧</h2>
<p>Have questions or feedback? Contact the project team via <a href="mailto:your-email@example.com">email</a>.</p>
</body>
</html>