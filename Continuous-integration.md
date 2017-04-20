# Travis CI

## Background
We have added Travis because it will be helpful when we add tests to the code. It will automate the testing process and we'll be able to see whether all of our commits pass the tests.

## Adding .travis.yml
It was not a straightforward process, as you have to define a configuration file for the specific projects and the libraries included. Also, the configuration file must be in the root directory of the project, but the gradle and project files are when directory deeper. This was solved by adding : 
`       before script: cd outlay`
After adding this, Travis was able to locate the gradlew file and build the project. 

## Result:
http://imgur.com/a/avy9P

[Issue #5](https://github.com/biharygergo/outlay/issues/5)