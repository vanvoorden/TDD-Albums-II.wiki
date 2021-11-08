We have a type to serialize a JSON object from a network response. We have another type to serialize an image from a network response. What we need is a type that can make an asynchronous network request to fetch that network response. In the previous version of our tutorial, we used the `NSURLSession` class to fetch a network response with a completion handler. Today, we can use the more modern version of this API with Swift Concurrency.

Add a new Swift file named `NetworkSession.swift`. Add this file to your `Albums` target and your `AlbumsTests` target. Let’s begin by defining the protocol interface we expect the Apple `URLSession` type to conform to.

```swift
//  NetworkSession.swift

import Foundation

protocol NetworkSessionURLSession {
  associatedtype URLSession : NetworkSessionURLSession
  
  static var shared: URLSession { get }
  
  func data(
    for: URLRequest,
    delegate: URLSessionTaskDelegate?
  ) async throws -> (
    Data,
    URLResponse
  )
}

extension URLSession : NetworkSessionURLSession {
  
}
```

Let’s slow down and put some thought into this. In previous chapters, we implemented our functionality with Swift type methods (and Objective-C class methods). This will we be our first time injecting a dependency on an instance method. Similar to our approach from the previous tutorial, we will use the `shared` instance on `URLSession` for our network requests. While an engineer could be free to create their own `URLSession` instance (and we might like an implementation with flexibility to accomodate that) you may also encounter types that enforce “only one” singleton (and trying to initialize an instance will either return the singleton instance or fail with a runtime assertion). The technique we practice here will scale to other types that have a dependency on a type with a singleton instance; we will see how to inject a test-double instance at compile-time (to spy and stub).

> The `URLSession` associated type overloads the `URLSession` class defined by Apple. The `shared` instance defined in our protocol is defined to return a `NetworkSessionURLSession.URLSession` (not a `Foundation.URLSession`). As a matter of personal style, feel free to implement more distict names in your own projects (if that would be more consistent with your own engineering conventions).

Let’s define the type (and method) we plan to test.

```swift
//  NetworkSession.swift

struct NetworkSession<URLSession : NetworkSessionURLSession> {
  
}

extension NetworkSession {
  static func data(for request: URLRequest) async throws {
    
  }
}
```

Add a new Swift file named `NetworkSessionTests.swift`. Add this file to your `AlbumsTests` target. Let’s define the test-double type we plan to inject.

```swift
//  NetworkSessionTests.swift

import XCTest

final class NetworkSessionTestCase : XCTestCase {
  private typealias NetworkSessionTestDouble = NetworkSession<URLSessionTestDouble>
}

extension NetworkSessionTestCase {
  final private class URLSessionTestDouble : NetworkSessionURLSession {
    static let shared = URLSessionTestDouble()
    
    var parameterRequest: URLRequest?
    var parameterDelegate: URLSessionTaskDelegate?
    var returnData: Data?
    var returnResponse: URLResponse?
    let returnError = NSErrorTestDouble()
    
    func data(
      for request: URLRequest,
      delegate: URLSessionTaskDelegate?
    ) async throws -> (
      Data,
      URLResponse
    ) {
      self.parameterRequest = request
      self.parameterDelegate = delegate
      guard
        let returnData = self.returnData,
        let returnResponse = self.returnResponse
      else {
        throw self.returnError
      }
      return (
        returnData,
        returnResponse
      )
    }
  }
}
```

This should look (mostly) familiar. For our previous test-doubles, we spied (and stubbed) type methods with type variables. Since we are now spying (and stubbing) on an instance method, we will use instance variables. For our previous test-doubles, we implemented a `tearDown` method after every test to give every test a consistent state. Let’s see what that looks like.

```swift
//  NetworkSessionTests.swift

extension NetworkSessionTestCase {
  override func tearDown() {
    URLSessionTestDouble.shared.parameterRequest = nil
    URLSessionTestDouble.shared.parameterDelegate = nil
    URLSessionTestDouble.shared.returnData = nil
    URLSessionTestDouble.shared.returnResponse = nil
  }
}
```

Let’s implement our first test. Let’s assume our `URLSession` type throws an error: no binary data was returned. Since we are going to test an asynchronous method, this will be an `async` test.

```swift
//  NetworkSessionTests.swift

extension NetworkSessionTestCase {
  func testError() async {
    URLSessionTestDouble.shared.returnData = nil
    URLSessionTestDouble.shared.returnResponse = nil
    
    do {
      _ = try await NetworkSessionTestDouble.data(for: URLRequestTestDouble())
      XCTFail()
    } catch {
      XCTAssertEqual(
        URLSessionTestDouble.shared.parameterRequest,
        URLRequestTestDouble()
      )
      XCTAssertNil(URLSessionTestDouble.shared.parameterDelegate)
      
      if let error = try? XCTUnwrap(error as NSError?) {
        XCTAssertIdentical(
          error,
          URLSessionTestDouble.shared.returnError
        )
      }
    }
  }
}
```

Command-U. Tests fail. This is the first test method we’ve implemented using Swift Concurrency. As of this writing, it seems that the `XCTAssertThrowsError` and `XCTAssertNoThrow` functions are not able to test our asynchronous method. We can still test if our method throws (or does not throw), we just implement our test method a little more primitively.

Let’s update our implementation to make use of our `URLSession` type.

```swift
//  NetworkSession.swift

extension NetworkSession {
  static func data(for request: URLRequest) async throws {
    try await URLSession.shared.data(
      for: request,
      delegate: nil
    )
  }
}
```

Command-U. Tests pass. Let’s implement the next test: a valid binary data was returned (and no error was thrown).

```swift
//  NetworkSessionTests.swift

extension NetworkSessionTestCase {
  func testSuccess() async {
    URLSessionTestDouble.shared.returnData = DataTestDouble()
    URLSessionTestDouble.shared.returnResponse = URLResponseTestDouble()
    
    do {
      let (
        data,
        response
      ) = try await NetworkSessionTestDouble.data(for: URLRequestTestDouble())
      
      XCTAssertEqual(
        URLSessionTestDouble.shared.parameterRequest,
        URLRequestTestDouble()
      )
      XCTAssertNil(URLSessionTestDouble.shared.parameterDelegate)
      
      XCTAssertEqual(
        data,
        URLSessionTestDouble.shared.returnData
      )
      XCTAssertIdentical(
        response,
        URLSessionTestDouble.shared.returnResponse
      )
    } catch {
      XCTFail()
    }
  }
}
```

Command-U. Our compiler fails. Let’s update the implementation to return the value from our `URLSession` type.

```swift
//  NetworkSession.swift

extension NetworkSession {
  static func data(for request: URLRequest) async throws -> (
    Data,
    URLResponse
  ) {
    return try await URLSession.shared.data(
      for: request,
      delegate: nil
    )
  }
}
```

Command-U. Tests pass. That’s all the work we need for this type. Our type is intended as a light-weight wrapper around the Apple `URLSession` class. We’ve seen a simple example of implementing our test-double pattern on a type that returns a singleton.

> The use of the `URLSession` as a generic parameter does not lead to an ambiguous conflict with the `URLSession` class defined by Apple; our `URLSession` is name-spaced (scoped) to our `NetworkSession` type. As a matter of personal style, feel free to implement more distinct names in your own projects (if that would be more consistent with your engineering conventions).
>
> If you did (for some reason) need to make use of the Apple `URLSession` class in this scope, you would include the name-space (`Foundation.URLSession`). Otherwise, the compiler will assume you are making use of the locally-scoped type.

Our next goal will be to wrap up our networking stack. We will pair this type with our previous types to serialize JSON objects (and images) from binary data.