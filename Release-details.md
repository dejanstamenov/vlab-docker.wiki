Following are the release details of each image:
* `v1.0` - contains simple HTML application (`vlab-docker-app`) that is hosted under Apache2.
* `v1.1` - in regards to the `Dockerfile`, same as `v1.0`. The `docker-compose` file is enhanced with detailed network configuration.
* `v1.2` - contains TCP server application built with .NET Core. The application accepts client requests streaming data and logs it. The TCP server is started by a command in the `docker-compose` file. The `Dockerfile` is also refactored using the multi-stage pattern.
* `v1.3` - contains TCP server application that can handle asynchronously user requests.
