# Postgres
**Prerequisite**: Postgres + Postgis

* **Create Database**: `psql -f Database/1_create_psql_database.sql`
* **Add Street Sweepings**: `psql -d denver_schedules_development -f Database/2_add_street_sweeping_routes.sql -U denver_schedules`
* **Add Reminders**: `psql -d denver_schedules_development -f Database/3_add_reminders.sql -U denver_schedules`

## Shape file to sql
`shp2pgsql -I -s 4326 [your shape file].shp > 2_add_street_sweeping_routes.sql`

## File Geodatabase to shape file
ogr2ogr -f "ESRI Shapefile" -overwrite streetsweeping.shp [file geodatabase].gdb/