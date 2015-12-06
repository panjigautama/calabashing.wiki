#### Running Test
---
To run your test:

```
calabash-android run <apkfile>.apk
```

Calabash-android will install an instrumentation along with your app when executing the app. We call this instrumentation for "test server". The "test server" has special permission that allows it to interact very closely with your app during test. Everytime you test a new binary or use an upgraded version of calabash a new test server will be build. The test server is an intrumentation that will run along with your app on the device to execute the test.

#### Generate Report
---
Cucumber can report results in several different formats, using formatter plugins. The available formatters plugins are:

1. HTML

```
calabash-android run <apkfile>.apk --format HTML --out <filename(optional)>
```
2. JSON

```
calabash-android run <apkfile>.apk --format JSON --out <filename(optional)>
````


#### Screenshot location
---

Screenshots are placed in the current working directory by default. The location can be changed by setting the SCREENSHOT_PATH environment variable.

```
SCREENSHOT_PATH=/tmp/foo/ calabash-android run
would cause the first screenshot to appear at /tmp/foo/screenshot_0.png.
```

