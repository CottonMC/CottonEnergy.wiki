Welcome to the cotton-energy wiki!
Cotton Energy is library to make simple, extensible power system. It uses [LibBlockAttributes](https://github.com/AlexIIL/LibBlockAttributes) to interact between blocks, items, or entities. This wiki documents some of the core characteristics of Cotton Energy and how to develop with it, along with notes on intended use of the API.

## Importing

Cotton Energy is available on the [Cotton](http://server.bbkr.space:8081/artifactory/libs-snapshot) repo. To import:

```gradle
repositories {
maven { url = "http://server.bbkr.space:8081/artifactory/libs-snapshot" }
}
dependencies {
modCompile "io.github.cottonmc:cotton-energy:<version>"
}
```
[![Maven metadata URL](https://img.shields.io/maven-metadata/v/http/server.bbkr.space:8081/artifactory/libs-snapshot/io/github/cottonmc/cotton-energy/maven-metadata.xml.svg)](http://server.bbkr.space:8081/artifactory/libs-snapshot/io/github/cottonmc/cotton-energy)