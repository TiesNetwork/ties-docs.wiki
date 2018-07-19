# Alpha version of Ties.DB is released!

You can install Ties.DB node here: https://github.com/TiesNetwork/ties.db/releases

This release is a preview of Ties.DB communication protocol and basic data manipulations. It represents a single node structure with direct communication endpoint for basic interactions.

## Features
* Automatic storage structure creation within TiesDB Ethereum contract (Rinkeby subnet as a default)
* Ties.DB protocol based on EBML
* Entry storage manipulation
* Read operations using TiQL (Ties Query Language)
* Basic support for data integrity and security (each entry should be signed by user)

## Resources
The following additional resources are available:
* Schema Designer UI (https://uiproto.tiesdb.com)
* NodeJS client (`npm install tiesdb-client`)
* Usage example (https://github.com/TiesNetwork/ties.db-client-example)
* Documentation (https://github.com/TiesNetwork/ties-docs/wiki)

## Limitations 
Alpha version is an early release to allow early adoption of Ties.DB by dApps currently in development. So it still has some limitations that will be lifted in future releases.
* There is only a Rinkeby connection (no connection to mainnet)
* User permissions for table and tablespaces are turned off (everyone is allowed to modify any tablespace)
* All database operations do not require cheques
* There may be a large number of BUGs! Please feel free to [submit](https://github.com/TiesNetwork/ties.db/issues) them.

Note that although the structure of the API is close to the final one there can be changes. Backward compatibility is not guaranteed until mainnet release.