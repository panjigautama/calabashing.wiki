#### Writing Steps
---
The Cucumber features goes in the features library and should have the ".feature" extension.

You can start out by looking at features/my_first.feature. You can extend this feature or make your own using some of the predefined steps that comes with Calabash.


#### Defining Steps
---
Let us look at the rename scenario and note where each step comes from:

```
Given I am on the Welcome Screen - App-specific
	Then I touch the "Email" input field - Calabash
	Then I use the keyboard and type "test@testname.com" - Calabash
	Then I use the keyboard and type "test" - Calabash
	Then I touch "SIGN IN" - Calabash
	Then I should see "Invalid Password!" - Calabash
```

Three of the steps were customized by test writer, while the others are predefined Calabash steps. You will, eventually, want to write your own steps. You’ll do this for a variety of reasons:

- A part of your UI is hard to distinguish with the predefined steps
- You want to abstract out elements or interactions with the UI (for platform differences)
- You want to reuse code between scenarios
- You want to change the step dialect

Steps are grouped into Scenarios which are like scripts but don’t have variables or branching. We can see that my scenario is called Renaming a document.

Each step is specified as a Given, a When, or a Then:

- Given sets up the preconditions of the test
- When specifies an action the user takes or acknowledges an event
- Then validates the state of the app

And, Or, and But can also be used to make the steps more readable. (The truth is that all these labels are ignored by the test runners and are there simply to make your tests more readable. Use them.)

Unfortunately, your scenarios can end up with a lot of duplicated code as features tend to get buried a few clicks away and usually involve some cleanup. That's why you should write your own app-specific step.

Custom defined steps can be useful to abstract parts of UI in order to smoorthly adapt as the application’s UI changes. That is, they can be used to decouple the test from the UI. However we must also be weary of our tests getting too abstracted from the UI. We might end up testing our own tests then.

#### Predefined Steps
---
The Cucumber features goes in the features library and should have the ".feature" extension.

You can start out by looking at features/my_first.feature. You can extend this feature or make your own using some of the predefined steps that comes with Calabash.

[See full list of canned steps here.](https://github.com/calabash/calabash-android/blob/master/ruby-gem/lib/calabash-android/canned_steps.md)
