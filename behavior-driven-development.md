#### Behavior-Driven Development
---

Imagine an entire app’s behavior described in the language of scenarios and steps. It would be a lot like a functional spec for the app. Perhaps we don’t want fall down the slipperly slope of overspecification, but there are certainly benefits to a written and always up to date description of an app’s behavior. For example, these steps are very close to being user documentation - perhaps we can have verifiable documentation too.

What if you wrote these scenarios before you wrote the app’s code? This is like Test Driven Development (TDD) where you write functional tests before writing the code that makes it pass. Since we are at a higher level of usage, this style is called Behavior Driven Development (BDD).

The BDD process goes something like:

- Imagine a new feature
- Document the feature as a set of user scenarios needed to exercise that feature
- Code and code until all the steps of #2 pass

There are three features that make BDD a powerful technique:

- The communication between developers and subject matter experts results in an ubiquitous language that minimizes misunderstandings as the application is developed.
- The acceptance tests provide clear and simple documentation about how the application should work.
- The application has tests that will notify developers if any future changes to the application break existing functionality.

Software development can be broadly lumped into one of two scenarios:

1. **Brownfield development** involves existing or legacy applications that require new features. In this scenario acceptance tests are written so that the new features do not introduce regressions. New features would also be covered by acceptances tests.
2. **Greenfield applications** are new projects. Ideally, acceptance tests are written before each feature is coded. Developers first implement the tests, and then write the application code to make the tests pass.

Cucumber, the tool that will execute these scenarios, is designed to handle this workflow and is a pleasure to use. It even handles executing undefined steps gracefully going so far as to stub out the code needed to define them.

In Cucumber, acceptance tests are known as features. Features are text files with the .feature extension that are written in plain language understood by developers and business users alike. A feature is used to test one particular function of an application. Features are broken down into one or more scenarios. A scenario describes a test that describes when some functionality of an application has been properly implemented. It exists within the context of the feature. A scenario is in turn subdivided into steps – a list of sentences that describe the pre-conditions for the scenario, the actions a user would take, and the expected results of the user’s actions. Each step is matched to a step definition - a piece of Ruby code that executes when the test runs.


#### BDD Workflow using Calabash
---

1. **Write the feature** – As described in the overview, the developer and a subject matter expert work together to write the Calabash feature. They create a .feature file that describes how the scenarios should work.
2. **Run the feature** – Next, the developer runs the feature that was created. It will fail because the steps have not yet been defined. However, Cucumber will help us out by providing some code snippets that we can use to create the step definitions.
3. **Create the Step Definitions** – Using the snippets that Cucumber provided in step #2, we create a Ruby source code file, and paste the snippet output into it.
Explore the Application using the Calabash Console – Not strictly necessary, this step involves starting up an instance of the Calabash console. The Calabash console is a command line utility that allows us to issue commands to the Calabash test server communicating with our app. We can use this to discover the Calabash queries necessary to interact with the UI object in the application.
4. **Update Step Definitions** – Once we have figured out the Calabash queries for locating and manipulating the UI object, we can use these - along with the Calabash API - to implement the step definitions.
5. **Run the Feature** – When the step definitions are finished, we can run the features. If this is a brownfield application, the functionality has already been coded and the tests should all pass. If this is a greenfield project, the tests will not pass as there is no application code – we will move on to step #7 below.
6. **Implement the Feature in the Application** – This step is only necessary in a greenfield project. The developer will shift attention to the application and write the code to implement the desired functionality, and make the test pass.
7. **Repeat** – Once the feature is implemented with a passing test, it is done. Time to move on and implement the next bit of functionality in the application.
