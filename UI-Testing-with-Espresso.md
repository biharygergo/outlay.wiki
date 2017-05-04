
## Adding Espresso to the project 
### Test directory
Espresso test must be placed in `app/src/androidTest/java` folder. This is the default location for instrumentation tests.
### Support library
You'll also need to make sure you have the `Android Support Repository` version 15+ installed.
### Dependecies
The build.gradle file of the module **app** has to be changed according to the below pattern.

    // build.gradle
    ...
    android {
        ...
        testBuildType "debug"
        ...
        defaultConfig {
            ...
            testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        }
    }

    dependencies {
        ...
        androidTestCompile('com.android.support.test.espresso:espresso-core:2.2') {
            // Necessary if your app targets Marshmallow (since Espresso
            // hasn't moved to Marshmallow yet)
            exclude group: 'com.android.support', module: 'support-annotations'
        }
        androidTestCompile('com.android.support.test:runner:0.3') {
            // Necessary if your app targets Marshmallow (since the test runner
            // hasn't moved to Marshmallow yet)
            exclude group: 'com.android.support', module: 'support-annotations'
       }
    }
### Run test
After the project has a proper instrumentation test it can be run via the `./gradlew connectedAndroidTest` command.
## Tests
### Login screen
#### Input validation
We created a few tests that check if error fields show up on invalid email/password entries. We tested the Login and Register screens as well to make sure everything works as expected.
#### Don't let invalid accounts inside
Another test ensures that we only let those users inside who have previously registered inside the application.
#### Signing in and signing out
The tests verify that Firebase login works for a normal as well as a guest user. 

![](https://raw.githubusercontent.com/biharygergo/outlay/d3e9475aaa6a2e2ee6f3ea37e1185f472b185d27/images/Screen%20Shot%202017-05-04%20at%2022.16.50.png)
### Main screen
#### Navigation
We test whether the drawer shows up and working when the user presses the back button.

Other tests make sure all tabs work properly in the ViewPager. 
#### Number pad
The number pad is an integral part of the application, so a test makes sure that it is working properly and the typed digits show up. 
#### Categories
The user can add and edit categories, so we made a few tests that ensure that this functionality is available.

![](https://raw.githubusercontent.com/biharygergo/outlay/d3e9475aaa6a2e2ee6f3ea37e1185f472b185d27/images/Screen%20Shot%202017-05-04%20at%2022.12.31.png)