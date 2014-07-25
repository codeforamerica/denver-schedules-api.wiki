# Postgres
**Prerequisite**: Postgres + Postgis

* **Create Database**: In the command line, `psql -f Database/run_all.sql`

## Shape file to sql
`shp2pgsql -I -s 4326 [your shape file].shp > 2_add_street_sweeping_routes.sql`

## File Geodatabase to shape file
ogr2ogr -f "ESRI Shapefile" -overwrite streetsweeping.shp [file geodatabase].gdb/