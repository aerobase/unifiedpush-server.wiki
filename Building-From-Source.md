### Prerequisites:
1. Maven 3.1.1.
2. git Client
3. Java 7+ JDK

### Target audience
Unifiedpush-server is an enterprise push notification server written in Java technologies. Our user interface was built using AngularJS & Bootatrap. This guide is intended for users who are building unifiedpush-server Server for the first time and are comfortable running some system administration operations, such as [Apache Maven](http://maven.apache.org/), [Git Client](git-scm.com/‎), [Linux RPM Build](http://www.rpm.org/max-rpm-snapshot/rpmbuild.8.html) Java and [NPM](https://www.npmjs.org/).  

### Unifiedpush-server
##### Source Checkout
    git clone https://github.com/C-B4/aerogear-unifiedpush-server.git
##### Build Unifiedpush-server
    mvn clean install
    mvn clean install -f build/pom.xml;