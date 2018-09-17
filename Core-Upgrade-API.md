Core upgrade information is retrieved from the URL https://api.calmpress.org/core/version-check/{protocol version} via a POST request.

The response will contain all the available versions in JSON format. The versions will include stable versions of major or patch releases, and the current development versions from the development branches.

The format of the response is a JSON which have a versions field which contains an array of versions indexed by its version name, each of which contains
* **version**   => The calmPress version string.
* **full**      => The URL of the zip file which contains both core code and default theme
* **core**      => The URL of the zip file which contains only core code
* **min_php**   => Minimal PHP version needed to run the version.
* **min_mysql** => Minimal MySQL version needed to run the version. The version number are expressed as MySQL version numbers and it is the client's responsibility to deduce the relevant MariaDB version numbers if needed.

For example 

`[
  { "version" : "0.9.9-dev", "full" : "https://downloads.calmpress.org/0.9.9-dev/full.zip", "core" : "https://downloads.calmpress.org/0.9.9-dev/core.zip", "min_php" : "5.2", "min_mysql" : "5.0"},
  { "version" : "0.9.9-beta", "full" : "https://downloads.calmpress.org/0.9.9-dev/full.zip", "core" : "https://downloads.calmpress.org/0.9.9-dev/core.zip", "min_php" : "5.2", "min_mysql" : "5.0"},
  { "version" : "0.9.9-rc", "full" : "https://downloads.calmpress.org/0.9.9-dev/full.zip", "core" : "https://downloads.calmpress.org/0.9.9-dev/core.zip", "min_php" : "5.2", "min_mysql" : "5.0"}
]
`