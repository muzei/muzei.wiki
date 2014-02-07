This page: **[api.muzei.co](http://api.muzei.co)**

Muzei offers a simple API that allows you to build your own wallpaper source.

### Getting Started

The Muzei API is pretty easy to get started with:

1. Add the API JAR (TODO:link) to your Android project. If you're using Gradle or Maven, the API JARs are in Maven Central. The coordinates are:

  `com.google.android.apps.muzei:muzei-api:+`

2. Create a new service that extends either the [`MuzeiArtSource`](http://api.muzei.co/reference/com/google/android/apps/muzei/api/MuzeiArtSource.html) or [`RemoteMuzeiArtSource`](http://api.muzei.co/reference/com/google/android/apps/muzei/api/RemoteMuzeiArtSource.html) class.
3. Add the corresponding `<service>` tag to your `AndroidManifest.xml` file and add the required `<intent-filter>` and `<meta-data>` elements.

Once you have both Muzei and your custom source installed, you should be able to choose your source in the Muzei customization screen.

A deeper discussion of the API, along with code snippets, is available in the [`MuzeiArtSource`](http://api.muzei.co/reference/com/google/android/apps/muzei/api/MuzeiArtSource.html) class reference.

### Sample Code

A complete example is available in the [example-source-500px](https://github.com/romannurik/muzei/tree/master/example-source-500px) directory.

### API Reference
The full API reference is available [here](http://api.muzei.co/reference).

### Changelog

*February 12, 2014*

  - Initial API release.