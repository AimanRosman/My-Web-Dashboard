# Sensor Monitoring and Complaint Dashboard

A PHP and MySQL learning project that combines sensor monitoring with a complaint submission workflow. The interface polls PHP endpoints for temperature, humidity, and ultrasonic distance readings, and provides a form for submitting a complaint with an image.

**Status:** local prototype. Database setup is incomplete in the repository, and the current implementation needs security work before internet deployment or use with real personal data.

## Features in the source

- Sensor cards refreshed at five-second intervals using jQuery.
- Temperature and humidity charts, plus an ultrasonic distance indicator.
- A PHP endpoint that accepts device readings and inserts them with a prepared statement.
- A complaint form with contact details, location, description, and image upload.
- A table for viewing submitted complaints.

## Stack and layout

The application uses PHP's MySQLi extension, MySQL, HTML/CSS, jQuery, Bootstrap, Chart.js, and ApexCharts. Some browser libraries are bundled locally and others load from CDNs.

| Path | Purpose |
| --- | --- |
| [projectfinal/index.php](projectfinal/index.php) | Main monitoring page and refresh loop |
| [projectfinal/kirimdata.php](projectfinal/kirimdata.php) | Device reading ingestion |
| [projectfinal/tempmonitor.php](projectfinal/tempmonitor.php), [hummonitor.php](projectfinal/hummonitor.php), [sensor.php](projectfinal/sensor.php) | Sensor value fragments |
| [projectfinal/chart.php](projectfinal/chart.php), [chart2.php](projectfinal/chart2.php), [chart3.php](projectfinal/chart3.php) | Chart and gauge rendering |
| [projectfinal/formindex.php](projectfinal/formindex.php) | Complaint form |
| [projectfinal/submitCompl.php](projectfinal/submitCompl.php) | Complaint and upload handler |
| [projectfinal/dashboard.php](projectfinal/dashboard.php) | Complaint listing |
| [projectfinal/assets/](projectfinal/assets/) | Bundled front-end libraries |

## Local exploration

Use an isolated development environment with PHP, the MySQLi extension, and MySQL. A PHP-capable local server is required; GitHub Pages cannot execute this application.

The repository does **not** include SQL migrations, a database export, or device firmware, so it is not currently a one-command setup. Before trying the interface:

1. Inspect the PHP files and their database queries.
2. Create disposable databases and tables matching the application queries. Sensor code expects `tbl_dht` with `ID`, `temperature`, `humidity`, `distance`, and `date`; complaint code expects `complaintform` with `id`, `name`, `email`, `contact`, `date`, `location`, `complaint details`, and `image`. Legacy fragments also refer to `ldr` or `ultrasonic` columns.
3. Replace the local database connection settings consistently, using a dedicated account with only the privileges it needs.
4. Use synthetic sensor values and fictional complaint details. Keep the server bound to localhost while reviewing the project.

After the application has been reviewed and the local database is configured, a development server can be started from the repository root:

```sh
php -S 127.0.0.1:8000 -t projectfinal
```

Open `http://127.0.0.1:8000/`. This command is a local development option; deployment and end-to-end operation have not been verified by this documentation review.

## Current limitations and next steps

Authentication and authorization are absent from the complaint dashboard and device ingestion endpoint. Form handling, output encoding, image upload validation, and database configuration need hardening before the app handles real data. Do not expose the current prototype publicly.

For a reproducible next version, add schema migrations and synthetic fixtures, centralize configuration outside the web root, validate inputs, use prepared statements throughout, store uploads safely, protect administrative views, and pin a consistent set of front-end libraries. Empty-database behavior and legacy sensor column names also need tests and cleanup.
