## Configuring Postgres Instance in Cloud SQL

  1. After installing the psql client on your computer and creating a Postgres 
     instance on Google Cloud Platform (GCP), record the IPv4 address of the 
     remote Postgres Instance. This is listed under IP address in the overview
     page of Cloud SQL.
     
     ![Configuring Postgres Instance 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Configuring%20Postgres%20Instance/ConfiguringPostgresInstance1.PNG)
  2. Click [What's my IP](http://ipv4.whatismyv6.com) to determine the IP address of your machine. Record the
     IPv4 address.
  3. On the overview page of CloudSQL, click on the instance you created.
  4. Click on the Authorizations Tab and then click on **Add Network**.
  5. You can enter the name of the IP address you are going to authorize for
     for access to this instance. In our current case, you are whitelisting the
     IP address the IP address of your current machine, so you can name it
     'Personal Machine'.
     
     ![Configuring Postgres Instance 1](https://github.com/cs327e-spring2018/snippets/blob/master/Screenshots/Configuring%20Postgres%20Instance/ConfiguringPostgresInstance2.PNG)
  6. Paste the IPv4 address of your machine in the **Network** text box.
  7. Now click **Done** and then click on **Save**. This will cause the instance to
     update, which will take a few minutes.
  8. Now that we have whitelisted our IP, we can connect to the remote Postgres
     instance from psql. 