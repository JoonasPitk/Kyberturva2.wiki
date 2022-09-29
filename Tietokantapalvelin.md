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
Tietokantapalvelimien keskitettyä hallintaa varten luotiin seuraavat palvelutilit:

| Name | Type | Description |
|---|---|---|
DBAgent | User | Hallinta-agentti
DBAnalysis | User | SQL Server Analysis Service
DBIntegration | User | SQL Integration Service (SIS)
DBServer | User | SQL Server Database Engine

Palvelutunnukset voidaan luoda [tämän tiedoston avulla](https://github.com/JoonasPitk/Kyberturva2/blob/main/docs/Palvelutilit.txt).


## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-porttiin `1433`.
| Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
SQL Server |  | Domain | Yes | Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any

Palomuurisäännön asetukset löytyvät [täältä](https://github.com/JoonasPitk/Kyberturva2/blob/main/docs/FirewallRuleSQLServer.txt).


## SQL Server  -protokollat
Palvelimella on käytössä seuraavat protokollat:
| Protocol Name | Status |
|---|---|
Shared Memory | Enabled
Named Pipes | Enabled
TCP/IP | Enabled

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:
| Name | Order | Enabled |
|---|---|---|
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Named Pipes | 3 | Enabled

