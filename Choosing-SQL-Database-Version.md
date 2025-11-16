The first decision is choosing which SQL database to use with the bot. This application uses Entity Framework Core (EFC) to store data in a SQL database. The following are freely available EFC data providers. The recommended version is _Sqlite_, unless you are familiar and/or have a favorite database.

Note:
- Once the database is chosen, it can't be _switched_ as part of the application. You will need to create a new database with the application, and manually transfer the prior data into the new database version.
- Also, if you used the prior bot version and it stored data in a 'datagram xml' file, then you will need to run the Import/Migration tool included with the [`2.0.0.0`](https://github.com/WrithemTwine/TwineChatBot/releases/tag/v.2.0.0.0_release) release to import the XML data into the new database. Unless you backup the data and change application settings, you will only be able to import the XML file once (if you chose one SQL database provider, and changed your mind for another provider).
- The Import/Migration tool will only be provided in future releases when a data migration is required. A data migration is an [`EFC term`](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli) to describe the process of updating database table(s) to have different field(s) to support new application features. A migration is not usually required, but sometimes necessary. For instance, this application required a data migration to add an "Announce" column to the "Channel Events" table to support the Twitch "Announcement" Api (which is a banner adornment added to a chat message for added effect).

* Cosmos (Azure)
* KNet (Apache Kafka(TM))
* MySql
* PomeloMySql
* PostGre
* Sqlite
* SqlServer

Correlate to these code distributions.

***

<img width="339" height="372" alt="image" src="https://github.com/user-attachments/assets/bf7ab5ab-502b-4674-ba81-b22fabf423a8" /> 

***

The _Sqlite_ version is recommended as a lite-weight version. The application permits saving logs and a database file within its own folder or within User/App Data/TwineStreamerBot folder. The Sqlite database will be stored in the chosen location.

The other versions are available if you are familiar and have access to those database software applications, and you wish to store your data within your chosen SQL database format. Some of these database versions have database viewing tools, should you wish to view the data from outside of this application. 

Any other version supported through EFC, https://learn.microsoft.com/en-us/ef/core/providers/?tabs=dotnet-core-cli, could be utilized with some additional modifications to the application code. Please submit an issue if you need help. 
Essentially, the data provider library requires the same EFC version as the application, version 2.0.0.0 uses EFC version 9. The project references must point to the EFC data provider library, typically excluding the other data providers to keep the application size much smaller. Also, different databases require certain username and connection strings to connect to the database, as configured within the DbContext configuration. This application provides popup forms to save these strings within the application user settings, so the strings can be retrieved to access the database each time the application opens. The EFC data provider library and DbContext configuration with the required connection strings (should be saved within Application user settings), are required to then rebuild the application code for using the chosen EFC data provider.