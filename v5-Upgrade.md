# Upgrading baur from Version 4 to 5

## Instructions

1. Install baur 5.x
2. *(Optional)* Create a backup of your baur database. This could be done with
   [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html).
3. Upgrade the baur database schema. Afterwards the database can not be used
	 anymore with older baur versions. To upgrade the baur database schema, run:

   ```sh
   baur upgrade db
   ```