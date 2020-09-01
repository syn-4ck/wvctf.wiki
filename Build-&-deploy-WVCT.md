# Build & deploy WVCT

## Requirements:

* **Java 8** JDK (recommended jdk1.8.0_251 or latest)
* **Apache Maven** (recommended 3.6.3)
* **Node v12** (recommended v12.16.2) with **NPM 6.14.x**
* **PostgreSQL** (v12 recommended) run in the default port (5432) with a empty database 'wvctf', user 'postgres' and password 'root'. For more security configure _**/src/main/resources/application.properties**_.
* **MongoDB** (v4.2 recommended) run in the default port (27017) with a empty database 'WVCTF', user 'root' and password 'toor' in the authentication database 'admin'. For more security configure _**/src/main/resources/application.properties**_.

## To build:

* Backend: (on <path>/wvctf)

	`mvn clean install`

* Frontend: (on <path>/wvctf/src/main/java/com/julianfm/wvctf/frontend)

	`npm install`

## To deploy:

* Backend: (on <path>/wvctf)

	`mvn spring-boot:run`

* Frontend: (on <path>/wvctf/src/main/java/com/julianfm/wvctf/frontend)

	`npm start`

For help, you have the script **run_script.bat** (only for Windows).

**Access to the web application**:

Open the browser and go to **http://[host]:3000**.