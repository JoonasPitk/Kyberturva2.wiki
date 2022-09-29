# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 -tietokantamoottoria.
```
SQL Server -asennushakemisto: C:\Program Files\Microsoft SQL Server\
SQL Server Instance ID: MSSQLSERVER

SQL Server System/User Directory: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
SQL Server Database Log: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
SQL Server Backup: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

Windows share name: MSSQLSERVER

SQL Server Analysis Data: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
SQL Server Analysis Log: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
SQL Server Analysis Temp: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
SQL Server Analysis Backup: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Configuration path: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112534\ConfigurationFile.ini
```
Täydellinen konfiguraatiotiedosto löytyy [täältä](https://github.com/JoonasPitk/Kyberturva2/blob/main/SQLServerConfiguration.txt).

## SQL Server -palvelutilit
Tietokantapalvelimien keskitettyä hallintaa varten luotiin seuraavat käyttäjätilit:

| Name | Type | Description |
|---|---|---|
DBAgent | User | Hallinta-agentti
DBAnalysis | User | SQL Server Analysis Service
DBIntegration | User | SQL Integration Service (SIS)
DBServer | User | SQL Server Database Engine


## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.