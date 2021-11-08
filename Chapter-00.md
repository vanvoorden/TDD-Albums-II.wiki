Let’s make another app!

In 2015, we built the TDD-Albums app.[^1] That tutorial walked us through building an iPhone App using Test-Driven Development (almost) every step of the way. In those days, we built our app code using Objective-C. We built our test code using Swift (which was, at the time, still a new language). Our app was simple, but demonstrated important patterns (like dependency-injection) that scale to more complex situations.

Times have changed, and so have (many of) the tools engineers use to build iPhone apps. Let’s try building a “modern” version of the original TDD-Albums app. We will choose Swift instead of Objective-C (most of the time). We will choose SwiftUI and Combine instead of UIKit. We will choose Swift Concurrency instead of Grand Central Dispatch. Our tools will have changed, but the most important decisions that we use to design and architect our app will have not. We will still write our test code first, we will still write our app code to make our test code pass, and we will still use dependency-injection to swap “production” logic with “test-double” logic when it is advantageous (and safe) to do so.

Our new app will preserve the same functionality that we built in 2015. We will request the Top Albums Chart from the iTunes Store. We will build a network request to download and serialize that JSON data. We will display the top albums in a list view. We will also build a network request to download and serialize album artwork.

As before, the goal of this tutorial is not to persuade you to use TDD in your own work. There are plenty of books and essays written by engineers like Kent Beck, Jon Reid, Martin Fowler, and Robert Martin that can help show you the compelling reasons to build your software with these patterns. I will assume you have already seen (and agree with) those arguments and would like another example to see how these patterns work in practice.

Let’s get started!

* Open Xcode and create a new project (Shift-Command-N).
* Select an iOS App from the project template.
* Our new Product Name will be `Albums`.
* Our Interface will be `SwiftUI`.
* Our language will be `Swift`.
* We will not choose to include Core Data.
* We will choose to Include Tests.

We now have a very basic SwiftUI app ready for development. Your new project should come with an `Albums` app target and an `AlbumsTests` unit testing bundle target. If your project is missing an `AlbumsTests` target, you can add one yourself. Xcode might have added an `AlbumsUITests` UI testing bundle target. We will only be using `AlbumsTests` (unit testing). You are free to delete `AlbumsUITests` (UI testing). Our testing will run faster without the extra target. You can also choose to disable `AlbumsUITests` in your Xcode scheme editor.

The `Albums` target and `AlbumsTests` target will need to make use of APIs released in iOS 15. Open your target settings and check that the `iOS Deployment Target` for `Albums` and `AlbumsTests` is set to (at least) `iOS 15.0`.

> The Initial Commit from the `main` branch contains a starting point with everything you need. You may start from that commit instead of creating your own Xcode project.

Go ahead and choose a simulator destination (Control-Shift-0). Run your tests from the new project (Command-U). Xcode should build your app target (`Albums`) and install to the simulator destination you chose, while your unit testing target (`AlbumsTests`) runs your (for now, zero) tests.

---

It’s time to write our first test. Let’s pause and put a little thought into the functionality of our app. We’ll try and pick an easy place to start. We would like to build some simple functionality (a type) that does one thing. We will then use that type to add some simple functionality to another type. We will compose these types together, but write (and test) them as independent pieces.

Our basic strategy will follow the pattern of our previous tutorial: we will start with networking logic, we will use that networking logic to build the models that provide data to our views, and we will then build the views to display that data.

Here’s the basic plan for how we would like to build this app:

* `NetworkDataHandler`: A type to check whether a network response was successful.
* `NetworkJSONHandler`: A type to serialize a network response to a JSON object.
* `NetworkImageSource`: A type to expose some low-level APIs for serializing binary data to an image.
* `NetworkImageSerialization`: A type to serialize binary data to an image.
* `NetworkImageHandler`: A type to serialize a network response to an image.
* `NetworkSession`: A type for asynchronously fetching binary data from the network.
* `NetworkJSONOperation`: A type for asynchronously fetching a JSON object from the network.
* `NetworkImageOperation`: A type for asynchronously fetching an image from the network.
* `AlbumsListModel`: A type for asynchronously fetching the Top Albums on iTunes.
* `AlbumsListRowModel`: A type for asynchronously fetching the artwork of one album.
* `AlbumsListRowView`: A type for displaying one album.
* `AlbumsListView`: A type for displaying all the Top Albums.
* `AlbumsApp`: A type for launching our app.

Those thirteen types correspond to the thirteen chapters in our tutorial. You are welcome to complete this tutorial at your own pace (as much or as little time as you need), but the chapters must be completely sequentially (since each chapter depends on the work of the previous chapter).

> Every chapter comes with a corresponding branch that contains the complete work of that chapter. For example, checking out the `chapter/00` branch will give you a project with the `NetworkDataHandler` and `NetworkDataHandlerTestCase` types complete and ready for testing. You are welcome to check out the `chapter/12` branch if you would like to “skip ahead” and see what the complete project looks like once all the types and tests are in place.

We will start with `NetworkDataHandlerTestCase`. This will be where we write the tests that specify the behavior of our `NetworkDataHandler`. Consistent with the practice of TDD, we will write app code to make our test code pass.

---

Add a new Swift file named `NetworkDataHandlerTests.swift`. You will choose to add this file to your `AlbumsTests` target. You will not choose to add this file to your `Albums` target. Our test code is not intended to ship to customers. It is “scaffolding” that we tear apart from our final product.

> Naming the file for our test type `NetworkDataHandlerTests` and the file for our production type `NetworkDataHandler` enables the Xcode Assistant to see that the two files are Counterparts. Displaying these two files side-by-side is one way to speed up your engineering velocity (and you may choose to practice this technique as we continue through the rest of this tutorial).

We now have an empty Swift file. Let’s go ahead and create our very first test.

```swift
//  NetworkDataHandlerTests.swift

import XCTest

final class NetworkDataHandlerTestCase : XCTestCase {
  
}

extension NetworkDataHandlerTestCase {
  func testError() {
    XCTFail()
  }
}
```

Let’s run this test to see what happens. Choose a simulator destination (Control-Shift-0) and run your test target (Command-U). Xcode will notify you that one test failed. This is expected (the `XCTFail` function is designed to fail). Inspect the Test Navigator (Command-6) to see the states of all your tests (green tests passed and red tests failed). You can also read information on your tests from the Report Navigator (Command-9).

> Our use of Swift Extensions to organize our tests is mostly a matter of arbitrary personal style. Our test method declarations are not arbitrary. Test method names must begin with `test` (lower-case) and should (by convention) follow camel-case (`testError` and `testSuccess`). Test methods must take no parameters and return no value. Test methods may choose to throw an error. Test methods may also choose to run asynchronously. Please reference “Defining Test Cases and Test Methods” from Apple for more details.[^2]
>
> It is considered a “best-practice” to name your test methods descriptively. While `testNumberOne` might be considered a “valid” name by Xcode, that doesn’t tell you very much about why the test failed. A name like `testAddNewAlbumFailsWhenTitleIsMissing` tells you exactly what the test was looking for. While it’s not so hard to track down the reason a test failed directly from Xcode, engineering on a larger project (with many engineers shipping many tests) might make use of CI (continuous-integration) tools that report the name of the failing test back to you without an easy integration right back to your IDE. The ability to see the name of the test that failed and immediately make a conjecture about why the failure happened (without taking the time to open Xcode to inspect the test) can help increase your engineering velocity.

The `testError` function does not tell us anything meaningful about our app. We just wanted a little practice to see how tests run (and fail). Let’s add some real behavior that we expect our app to perform. In the previous version of our tutorial, we used the `NSURLSession` class to asynchronously fetch data from the network with a completion handler. Let’s look at the more modern version of this API built on Swift Concurrency:

```swift
//  Foundation.NSURLSession

func data(
  for request: URLRequest,
  delegate: URLSessionTaskDelegate? = nil
) async throws -> (
  Data,
  URLResponse
)
```

This new API returns a `Data` and a `URLResponse` (unless an error is thrown). Let’s build our `NetworkDataHandler` type to take a `Data` and a `URLResponse` and perform some simple checks to tell us whether or not we should consider this network request “successful” (we return the `Data` back on success). Let’s start by writing our test code (with the assumption that the necessary app code should be in place; our app code “supports” our test code). We will start with verifying that our production code threw an error when the conditions were appropriate.

```swift
//  NetworkDataHandlerTests.swift

extension NetworkDataHandlerTestCase {
  func testError() {
    XCTAssertThrowsError(
      try NetworkDataHandler.data(
        with: DataTestDouble(),
        response: URLResponseTestDouble()
      )
    )
  }
}
```

Command-U. Our app fails to build. This is expected. We’ve made use of types and methods we haven’t even defined yet. Let’s start with the implementation of `NetworkDataHandler`. Add a new Swift file named `NetworkDataHandler.swift`. You will choose to add this file to your `Albums` target and your `AlbumsTests` target (we will need this type in our production app and we will also need this type for testing).

> The practice of writing your test code before your symbols have even been defined (leading to a compiler error) is an extreme example of writing “test-first”. In practice, you can choose to define your symbols first if the code-completion and syntax-checking features make writing test code easier, safer, and faster. Let experience be your guide. Try not to define implementation logic before your tests are defined.

We have a new Swift file. Let’s build out the simplest version of `NetworkDataHandler` that we can think of to pass our test. Consistent with the practice of TDD, we let our test code guide our app code; we try not to “look ahead” and code app implementation for test code that has not yet been written. Once our initial test passes, we then refine our test with more logic, refine our app code with more logic to pass that test, and repeat that cycle until our test code correctly verifies the logic we expect from our production types.

```swift
//  NetworkDataHandler.swift

import Foundation

struct NetworkDataHandler {
  
}

extension NetworkDataHandler {
  static func data(
    with data: Data,
    response: URLResponse
  ) throws {
    throw NSError(
      domain: "",
      code: 0
    )
  }
}
```

All we do is define a new struct type with one type method. You might have some questions about the design decisions we made here:

***“Why does this function need to belong to a type? Why not make this a global function?”***

While this function could exist “globally” (defined outside any type), it would make TDD more difficult when we want to “swap out” our production logic for test-double logic. We will see a real-world example of this when we work on image serialization using the `ImageIO` framework in a subsequent chapter.

***“Ok. Fair enough. So we want this function defined on a type. Why a struct? Why not a class?”***

If you followed along with the previous version of our tutorial, we made frequent use of “subclass and override” (a form of dependency-injection). The static (typed) nature of Swift encourages an alternative approach to dependency-injection (generics) we will make use of moving forward. Since we won’t need for the `NetworkDataHandler` type to carry any state, and we also won’t need to make use of polymorphism (because we no longer need to subclass `NetworkDataHandler`), Swift structs are the most appropriate choice.

We still have two compiler errors in our test code. Let’s write out these helper functions someplace. We’ll write six different helper functions just for our test target. These are just some simple (but repetitive) operations we don’t want to have to write over and over again. One easy place to put these is `AlbumsTests.swift`.

```swift
//  AlbumsTests.swift

import Foundation

func DataTestDouble() -> Data {
  return Data(UInt8.min...UInt8.max)
}

func HTTPURLResponseTestDouble(
  statusCode: Int = 200,
  headerFields: Dictionary<String, String>? = nil
) -> HTTPURLResponse {
  return HTTPURLResponse(
    url: URLTestDouble(),
    statusCode: statusCode,
    httpVersion: "HTTP/1.1",
    headerFields: headerFields
  )!
}

func NSErrorTestDouble() -> NSError {
  return NSError(
    domain: "",
    code: 0
  )
}

func URLRequestTestDouble() -> URLRequest {
  return URLRequest(url: URLTestDouble())
}

func URLResponseTestDouble() -> URLResponse {
  return URLResponse(
    url: URLTestDouble(),
    mimeType: nil,
    expectedContentLength: 0,
    textEncodingName: nil
  )
}

func URLTestDouble() -> URL {
  return URL(string: "http://localhost/")!
}

```

Command-U. Our test passes! We’ve started with one very simple test, then we wrote some very simple app code to make that very simple test pass. We will continue to refine our test until we have our production logic correctly defined.

> The `XCTAssertThrowsError` test function passes when the expression passed in throws an error. If the expression passed in does not throw an error, the `XCTAssertThrowsError` test function fails. The `XCTest` framework defines a number of test functions we will make use of throughout this tutorial. You are welcome to read the Apple documentation for more information on each test function we encounter.

Let’s start improving this test. We’ve tested that our production type throws any arbitrary error. Let’s try and refine this test and prove our production type is throwing a specific custom error type.

```swift
//  NetworkDataHandlerTests.swift

extension NetworkDataHandlerTestCase {
  func testError() {
    XCTAssertThrowsError(
      try NetworkDataHandler.data(
        with: DataTestDouble(),
        response: URLResponseTestDouble()
      )
    ) { error in
      if let error = try? XCTUnwrap(error as? NetworkDataHandler.Error) {
        XCTAssertEqual(
          error.code,
          .statusCodeError
        )
        XCTAssertNil(error.underlying)
      }
    }
  }
}

```

In this new version of our test, we continue testing that our production type throws an error. We now inspect that error and perform a test to verify it is the correct type (we expect `NetworkDataHandler.Error`). We will also check some properties we will define on the error type (`code` and `underlying`).

Command-U. Our compiler fails. We have not defined this error type. Let’s define this error type so our tests build.

```swift
//  NetworkDataHandler.swift

extension NetworkDataHandler {
  struct Error : Swift.Error {
    enum Code {
      case statusCodeError
    }
    
    let code: Self.Code
    let underlying: Swift.Error?
    
    init(
      _ code: Self.Code,
      underlying: Swift.Error? = nil
    ) {
      self.code = code
      self.underlying = underlying
    }
  }
}

```

Command-U. Our tests build and compile. We now fail because the `XCTUnwrap` correctly tells us that the `error` thrown is not of the correct type (we threw an `NSError`). Let’s fix that in our production implementation.

```swift
//  NetworkDataHandler.swift

extension NetworkDataHandler {
  static func data(
    with data: Data,
    response: URLResponse
  ) throws {
    throw Self.Error(.statusCodeError)
  }
}

```

Command-U. Tests pass. Let’s try and keep iterating on our tests. Our goal will be to write enough tests to cover all our necessary production logic. The documentation for `HTTPURLResponse` tells us we can expect that type to be returned by `URLSession` (our requests will be HTTP requests). We already wrote a test that makes use of `URLResponse`. Let’s write a new test that makes use of `HTTPURLResponse`. Let’s start by assuming our server returned a status code to indicate an error.

```swift
//  NetworkDataHandlerTests.swift

extension NetworkDataHandlerTestCase {
  private static var errorCodes: Array<Int> {
    return Array(100...199) + Array(300...599)
  }
}

extension NetworkDataHandlerTestCase {
  func testErrorWithStatusCode() {
    for statusCode in Self.errorCodes {
      XCTAssertThrowsError(
        try NetworkDataHandler.data(
          with: DataTestDouble(),
          response: HTTPURLResponseTestDouble(statusCode: statusCode)
        ),
        "Status Code \(statusCode)"
      ) { error in
        if let error = try? XCTUnwrap(
          error as? NetworkDataHandler.Error,
          "Status Code \(statusCode)"
        ) {
          XCTAssertEqual(
            error.code,
            .statusCodeError,
            "Status Code \(statusCode)"
          )
          XCTAssertNil(
            error.underlying,
            "Status Code \(statusCode)"
          )
        }
      }
    }
  }
}
```

Command-U. Tests pass. We haven’t changed any production logic. This new test code passes on the existing production logic. Is that okay? Maybe. Is it a sign that our production logic is lacking some additional work? Maybe. Let’s keep writing tests to see what happens.

> While it is not necessarily a bad thing to “loop over” many states inside one test, try to limit those changes to just one variable (here, we mutate just our status code). Try to break your tests apart if you need to mutate state across multiple variables. Also, try and pass some additional information to your test function `message` string parameter with your state clearly indicated (this will make it easier to quickly see why your tests would be failing.

We’ve written one test to handle an “unsuccessful” HTTP request. Let’s write one test to handle every status code we would consider a “successful” HTTP request (`200` to `299`). When the server tells us our request was successful, we would like `NetworkDataHandler` to return the `Data` back to us (without throwing an error). The `XCTAssertNoThrow` test function performs opposite to the `XCTAssertThrowsError` test function. `XCTAssertNoThrow` will pass when no error is thrown. Like `XCTAssertThrowsError`, `XCTAssertNoThrow` takes one expression to evaluate. We would like to take the `Data` and prove it was equal to the same `Data` we passed in. Since we want these two expressions to evaluate “inside” the `XCTAssertNoThrow` test function, we can wrap those multiple expressions in one closure and then `try` the closure (and an error would throw up and notify `XCTAssertNoThrow`).

```swift
//  NetworkDataHandlerTests.swift

extension NetworkDataHandlerTestCase {
  private static var successCodes: Array<Int> {
    return Array(200...299)
  }
}

extension NetworkDataHandlerTestCase {
  func testSuccess() {
    for statusCode in Self.successCodes {
      XCTAssertNoThrow(
        try {
          let data = try NetworkDataHandler.data(
            with: DataTestDouble(),
            response: HTTPURLResponseTestDouble(statusCode: statusCode)
          )
          XCTAssertEqual(
            data,
            DataTestDouble(),
            "Status Code \(statusCode)"
          )
        }(),
        "Status Code \(statusCode)"
      )
    }
  }
}
```

Command-U. Our compiler failed. Let’s update our production type to return a `Data` value (we previously returned no value).

```swift
//  NetworkDataHandler.swift

extension NetworkDataHandler {
  static func data(
    with data: Data,
    response: URLResponse
  ) throws -> Data {
    throw Self.Error(.statusCodeError)
  }
}
```

Command-U. Tests fail. Not only did this new test fail, we can inspect our tests with Xcode and see that this test failed for all one-hundred status codes we tried (`200` to `299`). That’s not good. Let’s go ahead and try to fix that in our production logic. Let’s try something simple.

```swift
//  NetworkDataHandlerTests.swift

extension NetworkDataHandler {
  static func data(
    with data: Data,
    response: URLResponse
  ) throws -> Data {
    return data
  }
}
```

Command-U. Our new test (`testSuccess`) passes on all one-hundred success codes, but our previous test (`testErrorWithStatusCode`) fails on all four-hundred error codes. Even worse, our original test (`testError`) also started failing. We should fix this. First, let’s reflect on what these tests taught us. We defined some basic functionality in our original tests. We then wrote some production logic to implement that basic functionality. We then defined some more advanced functionality in our new tests. We then refactored our original production logic to try and implement that advanced functionality. Our tests taught us that our refactoring introduced a regression (we broke some of our old functionality). While our example project is still in its early stages, the principles of TDD will scale to more complex applications. The ability to refactor code with confidence (and trust in your tests) will be one of the major benefits you will see from practicing TDD in your own projects.

Let’s update our production logic to try and correctly switch over these status codes.

```swift
//  NetworkDataHandler.swift

extension NetworkDataHandler {
  static func data(
    with data: Data,
    response: URLResponse
  ) throws -> Data {
    guard
      let statusCode = (response as? HTTPURLResponse)?.statusCode,
      200...299 ~= statusCode
    else {
      throw Self.Error(.statusCodeError)
    }
    return data
  }
}
```

Command-U. Tests pass! We’ve implemented some basic functionality to determine whether or not a `Data` should be considered successful (based on inspecting the `URLResponse`). Our next goal will be to make use of this type when we implement JSON serialization.

> Try to break your code. Think about all the ways an engineer could come in and write bugs in `NetworkDataHandler`. Run your tests. Did your tests fail? Are you ever able to write a bug without breaking your tests? Try this simple exercise after every chapter.

[^1]: eBay Software Foundation (2015). [TDD-Albums](https://github.com/eBay/TDD-Albums).

[^2]: Apple Inc. [Defining Test Cases and Test Methods](https://developer.apple.com/documentation/xctest/defining_test_cases_and_test_methods).