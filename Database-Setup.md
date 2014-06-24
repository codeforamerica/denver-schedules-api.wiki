# Postgres
**Prerequisite**: Postgres + Postgis

* **Create Database**: `psql -f Database/1_create_psql_database.sql`
* **Add Data**: `psql -d denver_schedules_development -f Database/2_street_sweeping_routes.sql -U denver_schedules`

## If you have your own shape file
`shp2pgsql -I -s 4326 [your shape file].shp > 2_street_sweeping_routes.sql`