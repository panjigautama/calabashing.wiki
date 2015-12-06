The most important benefit of Calabash is that you can write your test in business-readable domain-specific language, which means you should take the pre defined steps and write custom steps.

#### Pre Level: no customization.
---
We will start by writing a test that uses all pre-defined steps. In your test folder, open my_first.feature and type in following code (change my_username and my_password” to your username and password:

```
Given I wait for “Sign in” to appear
	Then I enter “my_username” into input field number 1
	And I enter “my_password” into input field number 2
	And I press the “Sign in” button
	And I press the “Enable” button
	And I wait for “Contacts” to appear
	When I press “Contacts”
	And I wait for “Echo” to appear
	And I touch the “Echo” text
	And I wait for “Voice call” to appear
	And I press “Voice call”
	And I wait for “00:05” to appear
	And I take a screenshot
	And I press image button number 3
	And I go back
	And I go back
	And I press “Sign out”
	And I press “Yes”
```

#### Level 1: Macro
---
You notice the pre level test is just like old style procedural program. For a block of code that does one thing, we can just use macro to group it into a new custom step. Here is how:

Go to the step_definitions folder in your test folder and open calabash_steps.rb, and add the following code to the end.

```
Given /^I am logged in as a tester$/ do
	macro 'I wait for "Sign in" to appear'
	macro 'I enter "my_username" into input field number 1'
	#replace my_username with your real username
	macro 'I enter "my_password" into input field number 2' 
	#replace with real password.
	macro 'I press the "Sign in" button'
	macro 'I press the "Enable" button'
	macro 'I wait for "Contacts" to appear'
end
```
now you can go back to your my_first.feature and replace the first block with just one line.

```
Feature: Voice Call
Scenario: As a valid user I can log in to Skype and make a voice call

Given I am logged in as a tester
	When I press “Contacts”
	And I wait for “Echo” to appear
	And I touch the “Echo” text
	And I wait for “Voice call” to appear
	And I press “Voice call”
	And I wait for “00:05” to appear
	And I take a screenshot
	And I press image button number 3
	And I go back
	And I go back
	And I press “Sign out”
	And I press “Yes”
```

#### Level 2: add Ruby/Cucumber code in calabash_steps.rb file in the test folder
---
For our tutorial, we want to add a custom step to make sure we are on the Skype home screen (not really necessary, but doing it for the purpose of the tutorial).
Notice that the “Share” EditText filed always say “Tell friends what you’re up to”, so we know when when see “Tell friends”, we are on the home screen. This tells us we can modify pre defined assert steps to do our job. Open [Assert Steps](https://github.com/calabash/calabash-android/blob/master/ruby-gem/lib/calabash-android/steps/assert_steps.rb) and copy

```
Then /^I see the text "([^"]*)"$/ do |text|
performAction('assert_text',text, true)
end
```
to the end of you calabash_steps.rb and change it to

```
Given /^I am on the Skype Home Screen$/ do
performAction('assert_text', 'Tell friends', true)
end
```
and add one line to your my_first.feature

```
Feature: Voice Call

Scenario: As a valid user I can log in to Skype and make a voice call
	Given I am logged in as a tester
	And I am on the Skype Home Screen
	When I press “Contacts”
	And I wait for “Echo” to appear
	And I touch the “Echo” text
	And I wait for “Voice call” to appear
	And I press “Voice call”
	And I wait for “00:05” to appear
	And I take a screenshot
	And I press image button number 3
	And I go back
	And I go back
	And I press “Sign out”
	And I press “Yes"
```

#### Level three: use your custom steps file in any test
---
The two levels above will only affect your current folder/project. To use your custom steps in any of your test, you can just put them in .rb file, and then include (require) them in your xxx_steps.rb in your test folder.
using examples from level 0, 1, 2 above, you can create a login.rb and put it in a location dedicated for Calabash rb files.
for example, in
/Users/your_user_name/rbfiles
folder, your create a login.rb file

```
require 'calabash-android/calabash_steps'

Given /^I am logged in as a tester$/ do
	macro ‘I wait for “Sign in” to appear’
	macro ‘I enter “tester.skype44” into input field number 1’ #replace 	my_username with your real username
	macro ‘I enter “ts44pass” into input field number 2’ #replace with real 	password.
	macro ‘I press the “Sign in” button’
	macro ‘I press the “Enable” button’
	macro ‘I wait for “Contacts” to appear’
end
```
now, you can use “Given I am logged in as a tester” in many test folders as long as your “require” it in your features/step_definitions/xxx_steps.rb such as this

```
require 'calabash-android/calabash_steps'
require '/Users/jfang/development/test/login'

When …. #now you can use “Given I am logged in as a tester” here
```
And your .feature file is not affect.

#### Level four: Best part! Java level customization! write your own server side code
---
In order to do this, you should understand how Calabash-Android works. Under the hood, Calabash communicates with a tiny http server it installed to your device. On that server side, it uses Robotium to interact with your app. Calabash is just the language that makes the communication easy to understand in plain language. If there is something your Calabash can not do but Robotium can do, you can white your own server side code and tell Calabash what sentense to use in order to do it. Let’s do an example.

Notice Calabash-android does not mimic phone rotation landscape or portrait, which often cause UI problems or even crash. In its document
[Canned Steps](https://github.com/calabash/calabash-android/blob/master/ruby-gem/lib/calabash-android/canned_steps.md)

it says this about rotation:

```
Rotation
These steps do nothing if you run them locally. If you run the test on LessPainful they will actually rotate the physical device.

Then /^I rotate the device to landscape$/
Then /^I rotate the device to portrait$/
```

However, Robotium IS able to set device landscape or portrait, you can find this method in Robotium doc

```
public void setActivityOrientation(int orientation)

```

So, we will write the Calabash server side code to set the screen to landscape, and create custom step to do it in Calabash! (for portrait just do the same thing)

**1) First, you need to clone the Calabash-android source code**, follow the instruction at
https://github.com/calabash/calabash-android/wiki/Building-calabash-android

**2) Then, using text editor or your IDE, add the java file to the source code.** For our example, I added SetLandscape.java under this folder:
calabash-android/ruby-gem/test-server/instrumentation-backend/src/sh/calaba/instrumentationbackend/actions/gestures

The code is:

```
#!java
package sh.calaba.instrumentationbackend.actions.gestures;

import com.jayway.android.robotium.solo.Solo;

import android.view.Display;
import sh.calaba.instrumentationbackend.InstrumentationBackend;
import sh.calaba.instrumentationbackend.Result;
import sh.calaba.instrumentationbackend.actions.Action;

public class SetLandscape implements Action {

@Override
public Result execute(String… args) {

InstrumentationBackend.solo.setActivityOrientation(Solo.LANDSCAPE);
return Result.successResult();
}

@Override
public String key() {
return “set_landscape”;
}
}
```

Have you been wondering what is those performAction (‘xxxx’, ‘xxx’, xx) is? It is the Ruby code to send the “key” to the server. I will show you how to use it in a bit.


**3) build Calabash that includes your own java code
.**You need Android SDK level 16 installed as well as bundler and rake. To build and install the gem go to the ruby-gem folder run rake install

```
cd ruby-gem
rake build
```

if your build is successful you should see something like this

```
BUILD SUCCESSFUL
Total time: 25 seconds
calabash-android 0.4.3.pre7 built to your/git/folder/calabash-android/ruby-gem/pkg/calabash-android-0.4.3.pre7.gem.
```
Then you can install the new gem you just built

```
sudo gem install /your/calabash/android/gitfolder/calabash-android/ruby-gem/pkg/calabash-android-0.4.3.pre7.gem
```

**4) Add custom step definition.
**
You really should add this custom step in a .rb file in the git folder and build it together with the java code. If you add it in a exsiting .rb file, you don’t need to even add the “require” in the files that will use it.

But I am being lazy here by adding it in test folder only. In your features/step_definitions/xxx_steps.rb or any .rb file in your dedicated Calabash folder (you learn this in level 2 and 3 above), just add

```
Then /^I set the screen to landscape$/ do
performAction('set_landscape')
end
```

now when your Calabash script says “Then I set the screen to landscape”, it will performAction(‘set_landscape’), which sends the key ‘set_landscape’ we defined ourself to the tiny http server on your device, which in turn runs the Robotium (java/android) code to set the phone to landscape.



