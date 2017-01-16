# codeception example tests

## preconditions
- installed Firefox v 45.0.2 (this version is important to avoid problems with current selenium version)
- installed Java Runtime Environment

## technology
- PHP
- Codeception
- Selenium Webdriver

## how to run
- clone/download the project to the root of your project (no subfolder). note: selenium and codeception is already part of the project
- run selenium (root): `java -jar selenium-server-standalone.jar`
- run the test (root): `php codecept.phar run tests/acceptance/ScenariosCest.php`


You can find the report file for failed test under `/tests/_output` (PNG + HTML). frequently reports should be in jenkins. to see the steps in console


