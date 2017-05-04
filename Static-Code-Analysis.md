# Static code analysis
## With Lint
### Usage
Easy to use, included in Android Studio.
### Problems found
1. Old libaries version number in gradle
2. Using deprecated resources
3. Should use “sp” instead of “dp” for text sizes
4. Hardcoded strings in resources
5. Using deprecated API
6. Redundant local variable
7. Unused assignment
8. Unused local variable
9. Using lamda instead of method reference
10. Null was not checked
11. Statement with empty body
12. Unused xml schema declaration
13. XML tag had empty body
14. Annotations were missing (NonNull)
15. Javadoc references could not be resolved
16. Access modifiers were not as strict as possible
17. Using deprecated methods
18. Unnecessary parameters in XML
### Problems solved
[Issue #6](https://github.com/biharygergo/outlay/issues/6)

## With SonarQube
### Usage
Downloaded SonarQube.
Added SonarQube plugin to Gradle.
### Problems found
1. Method parameters reused in method's body
2. Code did not comply with conventions (Java)
3. Duplicated code blocks
### Problems solved
[Issue #7](https://github.com/biharygergo/outlay/issues/7)