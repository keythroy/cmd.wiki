
### install & package

$ mvn clean package spring-boot:repackage

$ mvn clean install --also-make

### GlashFish

$ mvn -e glassfish:deploy

$ mvn war:war glassfish:deploy
             ¨         :redeploy

$ mvn embedded-glassfish:run
             ¨          :deploy
             ¨          :undeploy