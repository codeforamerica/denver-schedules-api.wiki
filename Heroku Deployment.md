**Prerequisite:** Familiarity with Heroku.

## Heroku Setup
In order to deploy .net to Heroku, you'll need to use a special buildpack.

1. Create a heroku app.
 * `heroku apps:create staging-denver-schedules-api --buildpack https://github.com/friism/heroku-buildpack-mono`
 * If app is already created without the buildpack, set it. It'll use it next time code is pushed. `heroku config:set BUILDPACK_URL=https://github.com/friism/heroku-buildpack-mono`. 
1. Add Database (Heroku requires a standard database in order to utilize PostGIS) 
 * `heroku addons:add heroku-postgresql:standard-yanari`
1. Push code.
 * `git push production master`
1. Create [environment vars](https://github.com/codeforamerica/denver-schedules-api/wiki/Environment-Variables).

## Database
The db username/password created will not have access to create tables/roles, etc. Instead, we'll push a copy of our local db.
 * `heroku pg:push [database] [your db env var, ie HEROKU_POSTGRESQL_RED_URL]`

## Follow the instructions to setup environment variables found in this wiki

## Verify
If the following url loads data, the code and db are set up.
 * http://[your app name here].herokuapp.com/schedules/streetsweeping?longitude=-104.95474457244&latitude=39.7659901751922&accuracy=0.63

## Helpful commands
* To run database queries `heroku pg:psql`