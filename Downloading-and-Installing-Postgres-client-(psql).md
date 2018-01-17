## Downloading and Installing PostgreSQL on Windows and OSX
1. Navigate to:
   https://www.enterprisedb.com/downloads/postgres-postgresql-downloads.

2. Select version **9.6.6** (This version is supported by CloudSQL in Google
   Cloud Platform) and then select your OS (Windows x86-32 or Windows x86-64
   or Mac OS X).
   To check if your computer has a 32 bit or 64 bit processor on Windows:
     i.   Press Windows + I
     ii.  Click on System > About
     iii. Your processor type will be listed under System Type

3. Install the downloaded package by following the steps in the installer.

4. Select an appropriate directory for PostgreSQL to be installed. Click
   **Next**.

5. Select an appropriate directory for PostgreSQL data to be stored. Click
   **Next**.

6. Select a password for database superuser. (Please remember this password
   for the rest of the semester by saving it or writing it down.) Click **Next**.

7. Select the port the server should listen on. Port 5432 should work fine.
   Click **Next**.
8. Select locale as 'English, United States'. Click **Next**.

9. Setup for PostgreSQL is now ready. Click **Next** to install PostgreSQL.

10. Click **Finish**.

## Accessing psql
The installation of PostgreSQL also installs a command line interface called
**SQL Shell (psql)**. By using the search tool of your OS and searching for
**SQL Shell (psql)** you can access this command line interface. Click to open
the command line.

1. When `Server [localhost]:` is displayed, press Enter.

2. After `Database [postgres]:` is displayed press Enter.

3. Press Enter when `Port [5432]:` is displayed.

4. Press Enter when `Username [postgres]:` is displayed.

5. When prompted for the password, enter the password selected by you during
   installation.

6. Now the following should be displayed:
```
psql (9.6.6)
Type "help" for help.

postgres=#
```
   **Windows users may get a warning, which can be ignored.**

7. Here you may enter SQL commands for carrying out various operations.