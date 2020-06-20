# About Transit Data

Transit data is [produced][p] and [hosted][h] so that it can be retrieved by an iOS app.

The app persists that data in a local database. It also bundles static files used to initialize that database if it's empty. 

Upon entering the foreground, the app requests the hosted data by specifying a "If-Modified-Since" value in its headers. The value used is the time the app's transit data was produced. If new data is available, it downloads it and replaces the contents of its database.

# Metadata notes

Transit data includes metadata about the origin (either `bundled` or `downloaded`) and the time the dataset was produced.

When the export script occurs, it sets the metadata's `created` date property to 5 minutes **ahead** of the actual time it was produced. This is done in order to create a 5 minute window where the data can be uploaded to the host. 

This allows the app to receive [304 Not Modified][304] HTTP responses until new data is uploaded. Otherwise, the app would receive [200 OK][200] HTTP responses because the data will always be uploaded after its creation.

# Producing Transit Data

Perform the following steps to produce new transit data:

1. Run the `stations-node` [export][p] script
2. Run the `stations-node` [copy][c] script
3. Commit and push the changes to the [stations-website][website] repository
4. Run the `stations-data` [import][i] command by specifying the `data-bundled.json` file created in step 1 as its input
5. Copy `stations-data`'s sqlite output to the iOS app's BundledTransitData [resource folder][rf]

[p]: https://github.com/laurentboileau/stations-node#exporting-data
[h]: https://github.com/laurentboileau/stations-website/tree/gh-pages/static  "Hosted Transit Data Files"
[c]: https://github.com/laurentboileau/stations-node#copying-exported-data
[website]: https://github.com/laurentboileau/stations-website  "Stations Website"
[i]: https://github.com/laurentboileau/stations-data#initializing-a-database-from-transitdatacodable-json  "Stations Data Import"
[rf]: https://github.com/laurentboileau/stations-ios/tree/develop/Stations/Stations/Resources/BundledTransitData  "BundledTransitData Resource Folder"
[200]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200  "200 OK"
[304]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304  "304 Not Modified"