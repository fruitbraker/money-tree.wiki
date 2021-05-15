Before you continue, please note that this is still an ongoing project and no releases have been made yet. Getting this to run is a very involved process and will require prior knowledge working with IntelliJ (Kotlin gradle projects), docker, and node (for frontend).

# Prerequisites

* Docker - There is a [docker-compose](https://github.com/fruitbraker/money-tree/blob/master/docker-compose.yml) that will run a Postgres and a pgAdmin instance in the background. 
* IntelliJ - If you don't have it installed, you can install the [here](https://www.jetbrains.com/idea/download). Make sure you also install the Kotlin plugin.
* Java SDK - I have Java 11 LTS installed. For windows users, you can install it with [AdoptOpenJdk](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot). Make sure you set your JAVA_HOME environment variable. For mac and Linux users, you can use OpenJdk
* For Windows 10 users, I highly suggest following the steps to [install the Windows Subsystem for Linux v2](https://docs.microsoft.com/en-us/windows/wsl/install-win10). This is will help setting up the frontend service easier.

# Some nice to haves
* Insomnia/Postman - To query with the backend service. For those who don't know, these are RESTful clients to work with API endpoints exposed by a service. You can checkout insomnia [here](https://insomnia.rest/)and postman [here](https://www.postman.com/product/rest-client/)
* DbVisualizer - This tool is neat to see how the tables are interacting with other tables in a visual way (great for seeing the flow of foreign key constraints). You can check it out [here](https://www.dbvis.com/).

# Getting this to run
* Clone the repository
* Have IntelliJ open `build.gradle` in the project root. Select open as project.
* Start the docker containers
* Open up PgAdmin and have it connect to the postgres database from the docker container. You might need to get the IP address found from the docker process.
* Copy and paste the sql file in the Persist module to generate the tables in pgAdmin
* Press play in MtApiMain.kt
