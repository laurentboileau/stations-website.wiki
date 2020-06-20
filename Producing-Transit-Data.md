Perform the following steps to produce new transit data:

1. Run the `stations-node` [export][e] script
2. Run the `stations-node` [copy][c] script
3. Commit and push the changes to the [stations-website][website] repository
4. Run the `stations-data` [import][i] command by specifying the `data-bundled.json` file created in step 1 as its input
5. Copy `stations-data`'s sqlite output to the iOS app's BundledTransitData [resource folder][rf]


[e]: https://github.com/laurentboileau/stations-node#exporting-data
[c]: https://github.com/laurentboileau/stations-node#copying-exported-data
[website]: https://github.com/laurentboileau/stations-website  "Stations Website"
[i]: https://github.com/laurentboileau/stations-data#initializing-a-database-from-transitdatacodable-json  "Stations Data Import"
[rf]: https://github.com/laurentboileau/stations-ios/tree/develop/Stations/Stations/Resources/BundledTransitData  "BundledTransitData Resource Folder"