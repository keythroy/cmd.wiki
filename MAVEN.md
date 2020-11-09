
### Install & Package

$ mvn clean install --also-make

### SpringBoot

$ mvn spring-boot:run

### Clean cache & debug

$ mvn clean dependency:tree

$ mvn clean compile

### Eclipse

$ mvn eclipse:eclipse

### JPA

$ mvn jpa-entity-generator:generateAll


### GlashFish

$ mvn -e glassfish:deploy

$ mvn war:war glassfish:deploy
             ¨         :redeploy

$ mvn embedded-glassfish:run
             ¨          :deploy
             ¨          :undeploy