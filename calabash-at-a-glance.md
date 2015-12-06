#### Calabash Android at a Glance - [Github Repo](https://github.com/calabash/calabash-android)
---
Calabash is a framework, designed to automate the acceptance testing process for mobile applications. Calabash is build on Cucumber, a popular open-source testing framework, and makes it possible to script acceptance tests for mobile applications that can be submitted to Xamarin Test Cloud and run against a large number of actual mobile devices. We specify these test using a language called Gherkin that codifies these phases of testing using natural language. This large scale testing provides valuable feedback on how an application performs on real devices, at a fraction of the cost and effort of manually testing on devices.

![image](https://developer.xamarin.com/guides/testcloud/calabash/creating-calabash-tests/Images/image1.png)

```
Scenario: Login
	Given I am on the Welcome Screen
	Then I touch the "Email" input field
	Then I use the keyboard and type "test@testname.com"
	Then I touch the "Password" input field
	Then I use the keyboard ant type "testmunk"
	Then I touch "SIGN IN"
	Then I wait
	Then I should see "Hello World"
	
Scenario : Wrong Login
	Given I am on the Welcome Screen
	Then I touch the "Email" input field
	Then I use the keyboard and type "test@testname.com"
	Then I use the keyboard and type "test"
	Then I touch "SIGN IN"
	Then I should see "Invalid Password!"
```