The last step to put this all on screen is a SwiftUI `App` type. When you created the `Albums` project, Xcode created the `AlbumsApp` type (and `AlbumsApp.swift`). Let’s see what we need to run our app.

```swift
//  AlbumsApp.swift

import SwiftUI

@main struct AlbumsApp: App {
  @StateObject private var model = AlbumsListModel<NetworkJSONOperation<NetworkSession<URLSession>, NetworkJSONHandler<NetworkDataHandler, JSONSerialization>>>()
}

extension AlbumsApp {
  var body: some Scene {
    WindowGroup {
      AlbumsListView<AlbumsListModel<NetworkJSONOperation<NetworkSession<URLSession>, NetworkJSONHandler<NetworkDataHandler, JSONSerialization>>>, AlbumsListRowModel<NetworkImageOperation<NetworkSession<URLSession>, NetworkImageHandler<NetworkDataHandler, NetworkImageSerialization<NetworkImageSource>>>>>(
        model: self.model
      )
    }
  }
}
```

There’s a lot going on here. We need to pass production types as generic parameters. This code will compile. There’s nothing “wrong” with this code, but we might want a way to clean up the presentation a little. Let’s see what this looks like once we use type aliases to help define our generic types.

```swift
//  AlbumsApp.swift

@main struct AlbumsApp: App {
  @StateObject private var model = ListModel()
}

extension AlbumsApp {
  private typealias JSONHandler = NetworkJSONHandler<NetworkDataHandler, JSONSerialization>
  private typealias ImageHandler = NetworkImageHandler<NetworkDataHandler, NetworkImageSerialization<NetworkImageSource>>

  private typealias JSONOperation = NetworkJSONOperation<NetworkSession<URLSession>, JSONHandler>
  private typealias ImageOperation = NetworkImageOperation<NetworkSession<URLSession>, ImageHandler>

  private typealias ListModel = AlbumsListModel<JSONOperation>
  private typealias ListRowModel = AlbumsListRowModel<ImageOperation>

  private typealias ListView = AlbumsListView<ListModel, ListRowModel>
}

extension AlbumsApp {
  var body: some Scene {
    WindowGroup {
      ListView(
        model: self.model
      )
    }
  }
}
```

This might help communicate a little more clearly what is happening. While this tutorial was generally conservative with defining type aliases, you can see that passing too many generic parameters all at once can make code difficult to read.

Command-U. Tests pass. Let’s try running the app in simulator. Choose a simulator destination (Control-Shift-0). Run the app (Command-R). The app will launch, make a network request to the Apple server, display the Top Albums in a SwiftUI `List`, and make network requests to display `Album` artwork.

In all that work and all those chapters, we never once needed to run a “real” network request. We never needed to serialize a “real” image. We wrote all those types trusting in our tests. When we trust our tests, we trust our types. We wrote simple tests, and wrote simple types to make those simple tests pass. When we needed more complex types, we composed those simple types together.

The app we built together is not the most complex app in the world, but it’s also not the simplest. If you understand the design-patterns and strategies we saw here (dependency-injection, generic types, and composition), you can try this for yourself in your next project.

We learned TDD by building an app from scratch. What would TDD look like on an existing app? It depends. If the app was built using the same design patterns we’ve seen here, that would make things easy. If the app was built with many “hidden” dependencies, that would make things more difficult. Trying to implement testable code when making use of code that is not very testable requires some techniques that are outside the scope of this tutorial. For a more advanced discussion on this topic, try “iOS Unit Testing by Example” by Jon Reid.[^1]

That about does it for the tutorial. We’ve covered a lot of ground together. Thanks for following along. Learning new topics and skills can be challenging. Try taking what you’ve learned out into the real world. Try some pair-programming to learn from someone more experienced than you. Try some pair-programming to teach what you’ve learned to someone less experienced than you. Try to keep an open mind. While this tutorial was conceived as a pair-programming exercise with information flowing “one direction”, try to bring your own creativity and experience to your own work.

*In the beginner’s mind there are many possibilities, but in the expert’s there are few.*[^2]

[^1] Reid, Jon (2020). [iOS Unit Testing by Example](https://pragprog.com/titles/jrlegios/ios-unit-testing-by-example/).

[^2] [Shoshin](https://en.wikipedia.org/wiki/Shoshin).