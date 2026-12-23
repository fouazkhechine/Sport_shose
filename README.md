# SoleVault — Premium Sport Shoes Catalog

SoleVault is a sport-shoes catalog web application with a Vue 3 storefront-style frontend and a Flask REST API backed by MySQL. Visitors can browse premium shoe brands and search the catalog, while product data is served from the backend API.

## Key features

- Product catalog with brand browsing (Nike, Adidas, New Balance and more)
- Product search (jQuery-powered)
- Add-product and view-products screens
- REST API endpoint serving products from MySQL
- Responsive, dark premium-style UI

## Tech stack

- Vue 3 (CDN) and jQuery on the frontend
- Flask and Flask-CORS (Python) REST API
- MySQL (`mysql-connector-python`)

## Project status

Featured project. This is the main version of SoleVault; `Sport_shose12` is an earlier/alternate structure of the same project.

## Running locally

```bash
pip install -r requirements.txt
python app.py
```

Configure your MySQL connection in `config.py`, then open `index.html` (or serve the folder with any static server) so the frontend can reach the Flask API.
