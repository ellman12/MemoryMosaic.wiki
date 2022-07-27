Downloading and installing PSS is pretty simple. On your server Windows PC, go to the [Releases](https://github.com/ellman12/Photos-Storage-Server/releases/) page, download the source code of the most recent version, and unzip it to wherever you want.<br>
Next, download and install .NET 6 and the latest version of PostgreSQL. Leave all the PostgreSQL settings at the default.<br>
Then, open the source code folder in a terminal, and `cd` into `PSS-Init`, and run ```dotnet run``` to run the initialization program. This will take you through all the steps necessary to set PSS up for first time use.

In `launchSettings.json`, change the `applicationUrl` from `localhost` to whatever the IP of the server PC is. E.g., `"applicationUrl": "https://192.168.1.1:5001",`.

Once that finishes, type `cd ..` and then `cd PSS`. From here, type `dotnet run` to run PSS itself. You should be able to view PSS on any other PC on the network. Every time you want to start up PSS, you will have to enter this folder and do `dotnet run`.