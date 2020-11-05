
### Install & Package

$ mvn clean package spring-boot:repackage

$ mvn clean install --also-make

### JPA

$ mvn jpa-entity-generator:generateAll

### SpringBoot

$ mvn spring-boot:run

$ mvn spring-boot:repackage

### GlashFish

$ mvn -e glassfish:deploy

$ mvn war:war glassfish:deploy
             ¨         :redeploy

$ mvn embedded-glassfish:run
             ¨          :deploy
             ¨          :undeploy