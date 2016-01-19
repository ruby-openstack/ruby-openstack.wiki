If you want to hack on the source code and provide a patch or pull request, please make sure you provide unit tests for the changed functionality and all other tests are still passed. To run the test suite:

## Installation
```
gem install mocha
gem install test
```

## Running the whole test suite
```
cd test
./runner.rb
```

## Running a single test case
```
cd test/unit
ruby servers_test.rb
```