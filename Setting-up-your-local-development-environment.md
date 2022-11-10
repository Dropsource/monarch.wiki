The Monarch team has worked hard to make the contribution workflow easy. 
The Monarch repo has many build scripts which ease the contribution experience.

The build scripts can be run from macOS or Windows. We hope to add Linux support
very soon.

The steps below will help you set up Monarch in your local environment.

1. Clone this repo to your local environment.

2. Create a `cli/lib/settings.dart` file with these contents:
```dart
const kDeployment = 'local';
const kElasticsearchEndpoint = '';
const kElasticsearchUsername = '';
const kElasticsearchPassword = '';
const kVersionApiUrl = '';
```

3. Create a file `tools/local_settings.yaml`, and declare the paths to the 
   local Flutter SDKs you want to use for Monarch:
```yaml
local_flutter_sdks:
  - /Users/bob/development/flutter-sdks/beta
  - /Users/bob/development/flutter-sdks/stable
```

4. Run `dart pub get` inside the tools directory:
```sh
$ cd tools
$ dart pub get
```

5. From the monarch root directory, build all the monarch modules:
```sh
$ dart tools/build.dart
```

If you want to build a specific module, then you can run either of these scripts:
```sh
$ dart tools/build_cli.dart
$ dart tools/build_controller.dart
$ dart tools/build_platform.dart 
$ dart tools/build_preview_api.dart
$ dart tools/build_internal.dart
```

The build scripts will output the built artifacts to the out directory.

6. Run the tests:
```sh
$ dart tools/run_tests.dart
```

7. Run the version of Monarch you just built against a new Flutter project:
```sh
$ flutter create my_project
$ cd my_project
$ /path/to/out/monarch/bin/monarch init
$ /path/to/out/monarch/bin/monarch run --verbose
```

To make things easier, you could add the `out/monarch/bin` directory to your PATH.
