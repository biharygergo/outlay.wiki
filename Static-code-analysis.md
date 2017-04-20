# Static code analysis
## With Lint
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
1. 21b973a5e030f183933d8c8072c37b12e91c56bd
2. 4204266ab7453346af206c68302d1d3c95c54220
3. 3e2f07d488ece4ba2fa1fa7e053f81f5e2c4838a
4. 9a055e127c27f4cab573122b71647896663a8631
5. a672350409b44233f994864f6fe5fa99ae3b909b
6. dc2e7fca77cdb61edb02d9eae4a39cfe9bc50a89
7. 1542e22b01360bcfb89e5b5a7f767609e2432b88
8. f81db95defc93c26ba1fafe77348e83bfd22c1f4
9. 1fefe8951824af59e520b3e405dfca0a7a3bc843
10. 138e923d01715908b5ee0e4d4d7f18d05e4a5acd
11. d7f9d9ca06fbd844ea91be8e7a9989c09d0a7ff8
12. cf674c8df99e84a2d280787ebbcec3ff3a701306
13. e1af2c444ad98b200c568a7bedb65308ad5ecfd4
14. 3eeed4fbc62774d00159109a4c061e91a6d303b7
15. f408005c6b393e63e749794dc1b912c1d654d2a0
16. 6d8c75a856ae1b032d8ec5d075ce87bbdd169ec7
17. 8daf21894f9dd0c80dbbd8e3d199ee14972a21ab
18. 010fe3bf169aca6cf0c01b3cffbfeacec72efb44

## With SonarQube
### Problems found
1. Method parameters reused in method's body
2. Code did not comply with conventions (Java)
3. Duplicated code blocks
### Problems solved
1. 2978b100d6e12300f4c09175ab3f632d0f3afab7
2. fc687eb022100309631fd991c39e92593cc2b821
3. 51ef4c8501f29fb3fb07e642cd789b75cfb76e97