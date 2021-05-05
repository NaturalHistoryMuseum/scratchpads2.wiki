Scratchpads developers can run automated unit tests to check their code is functioning correctly.

To do this, follow the following steps:

 - Start your docker instance (see the README.md file for more info)
 - Log into docker with `make bash`
 - Enable the simpletest module with `drush en simpletest`
 - Run tests with `php scripts/run-tests.sh`

## Run tests for specific modules

You can run tests for all custom modules using the following command:

```bash
php scripts/run-tests.sh --directory sites/all/modules/custom/
```

For a specific module, just change the directory argument to be the directory of the module to test

This currently outputs a lot of garbage HTML content, which you can ignore using an awk script:

```bash
php scripts/run-tests.sh --directory sites/all/modules/custom/ |  awk 'BEGIN { out=1 } { if($1=="<!DOCTYPE"){ out=0; } if(out==1){print $0} if($1=="</html>") { out=1;} }'
```

## Get detailed test results

By default the test runner will only tell you how many test succeeded or failed. To get detailed results, including which tests passed and failed, use the `--verbose` flag. You can also ignore the passed tests with an awk script:

```bash
php scripts/run-tests.sh --directory sites/all/modules/custom/scratchpads/scratchpads_vocabularies/ --verbose | awk 'BEGIN { out=1 } { if($1=="Pass") { out=0 } if($1=="Fail" || $0==""){ out=1} if(out==1) {print $0} }'
```