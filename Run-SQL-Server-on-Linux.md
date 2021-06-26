#### Switch to SQL Server on Linux container
* [Install and connect container](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker)
* [Configure Docker container](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-configure-docker)

#### Run SQL Server on Linux locally
```
docker run -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=<YourStrong!Passw0rd>' \
    --name sqlserver \
    -p 1433:1433 \
    -v sqlvolume:/var/opt/mssql \
    -d mcr.microsoft.com/mssql/server
```
