# Code coverage with JaCoCo

## Integration
To be able to use JaCoCo for code coverage test, we only had to put this line into the Gradle file:

    testCoverageEnabled = true

Then we just opened the terminal, and run this command:

    gradlew createDebugCoverageReport

First it didn't generate the code coverage results correctly, because the Espresso library needed to be updated from version 2.2 to 2.2.1. But after the update, we found the results we wanted in folder build/reports/coverage/debug.

We can see the results here:

![General JaCoCo report](https://raw.githubusercontent.com/biharygergo/outlay/e9d8944d7d2678179ca26e387f45bb691ca169a0/images/jacoco_1.jpg)

![A more specific report](https://raw.githubusercontent.com/biharygergo/outlay/e9d8944d7d2678179ca26e387f45bb691ca169a0/images/jacoco_2.jpg)