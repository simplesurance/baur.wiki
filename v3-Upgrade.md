# Upgrading baur from Version 2 to 3

## Instructions

1. Install baur 3.x
2. Upgrade the configuration files in your repository by running:

   ```sh
   baur upgrade configs
   ```

3. *(Optional)* Create a backup of your baur database. This could be done with
   [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html).
4. Upgrade the baur database schema. When this has been done, the database can
   not be used anymore with older baur versions. To upgrade the baur database
   schema, run:

   ```sh
   baur upgrade db
   ```

5. *(Optional)* If you had installed the bash completion script, upgrade it by
   running:

   ```sh
   baur init bashcomp
   ```
