## Connecting to remote Postgres instance on Cloud SQL from psql

  1. Open **Commmand Prompt** on Windows or **Terminal** on OSX.
  2. Type in the following:
     ```
     psql "sslmode=disable dbname=postgres user=postgres hostaddr=[INSTANCE_IP]"
     ```
     
     Replace **[INSTANCE\_IP]** with the IP Address of the Postgres Instance you
     created.
     For example:
     
     ![Connecting from psql to Postgres Instance 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Connecting%20from%20psql%20to%20CloudSQL/ConnectingFromPSQL1.PNG)
  3. Enter the password for the instance. When you enter the password, no
     indications such as asterisks or dots shall be displayed on the command 
     line.
  4. On entering the correct password, you will see the following:
     (Windows users can ignore the warning.)
     
     ![Connecting from psql to Postgres Instance 2](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Connecting%20from%20psql%20to%20CloudSQL/ConnectingFromPSQL2.PNG)
  5. To test the connection enter the following command:
     
     ```
     SELECT inet_server_addr();
     ```
     
  6. If you see the following query result with the IP address of your instance,
     the connection has been successfully established.
     
     ![Connecting from psql to Postgres Instance 3](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Connecting%20from%20psql%20to%20CloudSQL/ConnectingFromPSQL3.PNG)