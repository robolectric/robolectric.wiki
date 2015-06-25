# How to Report Issues

### Purpose

The Robolectric Github repository issue tracker is not a support forum. The issues it contains are known issues with Robolectric and tracks enhancement requests, for people working directly with source code. Please search existing issues (including closed ones) before submitting new reports. 

### Before reporting any issues
 - Use [Google](http://www.google.com/) to search for your your `failed test` or `stacktrace`
 - Use [StackOverflow](http://stackoverflow.com/search?q=robolectric)
 - [Search](https://github.com/robolectric/robolectric/issues) existing issues in the `issue tracker`
 - When researching, keep track of what you find, links to other sites as well as related issues

### General Outline
 - A title that summarizes the specific problem
   - Issue titles should be [clear and specific](https://github.com/robolectric/robolectric/issues/1855)
 - A meaningful summary
   - Include as many [details](https://github.com/robolectric/robolectric/issues/1733) about the issue as possible
   - Include stacktraces
 - Android version(e.g. `@Config(sdk = 16)`)
   - Robolectric [supports](https://github.com/robolectric/robolectric/blob/ed57c3393646ca79bc69d4958feeca583c0850a6/scripts/deploy-release.sh) APIs: 16, 17, 18, 19 and 21
 - Reproduction steps
   - [Example code](https://github.com/robolectric/robolectric/issues/1834)(implementation and Robolectric test when applicable)

#### Spread the word

Reference this page when issues are created and are missing the steps in the above outline. 