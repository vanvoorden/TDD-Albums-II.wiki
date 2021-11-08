Let’s try another task a lot of engineers out there will have experience with: requesting an image from the network. Our strategy will be similar to the previous chapter: we will build one type (and one method) that accepts a request as input and returns an image asynchronously. We will compose two of our previous types together to help us.

Add a new Swift file named `NetworkImageOperation.swift` Add this file to your `Albums` target and your `AlbumsTests` target. We will follow a similar approach to the last chapter: we want one type to fetch binary data from the network and one type to serialize that binary data to an image.

```swift
//  NetworkImageOperation.swift

import Foundation

protocol NetworkImageOperationSession {
  static func data(for: URLRequest) async throws -> (
    Data,
    URLResponse
  )
}

extension NetworkSession : NetworkImageOperationSession where URLSession == Foundation.URLSession {
  
}

protocol NetworkImageOperationImageHandler {
  associatedtype Image
  
  static func image(
    with: Data,
    response: URLResponse
  ) throws -> Image
}

extension NetworkImageHandler : NetworkImageOperationImageHandler where DataHandler == NetworkDataHandler, ImageSerialization == NetworkImageSerialization<NetworkImageSource> {
  
}
```

We say that `NetworkImageHandler` conforms to `NetworkImageOperationImageHandler` only if the `ImageSerialization` generic parameter is `NetworkImageSerialization` (and only if the `ImageSource` parameter of `NetworkImageSerialization` is `NetworkImageSource`).

> Programming with generic types that take one or more generic types as parameters can be a powerful tool for static dependency-injection, but it can lead to bulky code. As a matter of personal style, you also have the option to use type aliases to simplify declarations in your personal projects.

Let’s define the type (and the method) we plan to test.

```swift
//  NetworkImageOperation.swift

struct NetworkImageOperation<
  Session : NetworkImageOperationSession,
  ImageHandler : NetworkImageOperationImageHandler
> {
  
}

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws {
    
  }
}
```

Add a new Swift file named `NetworkImageOperationTests.swift`. Add this file to your `AlbumsTests` target. Let’s define the two test-double types we will plan to inject.

```swift
//  NetworkImageOperationTests.swift

import XCTest

final class NetworkImageOperationTestCase: XCTestCase {
  private typealias NetworkImageOperationTestDouble = NetworkImageOperation<SessionTestDouble, ImageHandlerTestDouble>
}

extension NetworkImageOperationTestCase {
  private struct SessionTestDouble : NetworkImageOperationSession {
    static var parameterRequest: URLRequest?
    static var returnData: Data?
    static var returnResponse: URLResponse?
    static let returnError = NSErrorTestDouble()
    
    static func data(for request: URLRequest) async throws -> (
      Data,
      URLResponse
    ) {
      self.parameterRequest = request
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

extension NetworkImageOperationTestCase {
  private struct ImageHandlerTestDouble : NetworkImageOperationImageHandler {
    static var parameterData: Data?
    static var parameterResponse: URLResponse?
    static var returnImage: NSObject?
    static let returnError = NSErrorTestDouble()
    
    static func image(
      with data: Data,
      response: URLResponse
    ) throws -> NSObject {
      self.parameterData = data
      self.parameterResponse = response
      guard
        let returnImage = self.returnImage
      else {
        throw self.returnError
      }
      return returnImage
    }
  }
}
```

This looks familiar. We spy and stub type methods by writing to type variables. We want every test to have a consistent state. Let’s add the `tearDown` method.

```swift
//  NetworkImageOperationTests.swift

extension NetworkImageOperationTestCase {
  override func tearDown() {
    SessionTestDouble.parameterRequest = nil
    SessionTestDouble.returnData = nil
    SessionTestDouble.returnResponse = nil
    
    ImageHandlerTestDouble.parameterData = nil
    ImageHandlerTestDouble.parameterResponse = nil
    ImageHandlerTestDouble.returnImage = nil
  }
}
```

Let’s implement our first test. Like we did in our last chapter, we’ll start with the network session throwing an error (which should imply that no image was returned).

```swift
//  NetworkImageOperationTests.swift

extension NetworkImageOperationTestCase {
  func testSessionError() async {
    SessionTestDouble.returnData = nil
    SessionTestDouble.returnResponse = nil
    
    ImageHandlerTestDouble.returnImage = nil
    
    do {
      _ = try await NetworkImageOperationTestDouble.image(for: URLRequestTestDouble())
      XCTFail()
    } catch {
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertNil(ImageHandlerTestDouble.parameterData)
      XCTAssertNil(ImageHandlerTestDouble.parameterResponse)
      
      if let error = try? XCTUnwrap(error as? NetworkImageOperationTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .sessionError
        )
        if let underlying = try? XCTUnwrap(error.underlying as NSError?) {
          XCTAssertIdentical(
            underlying,
            SessionTestDouble.returnError
          )
        }
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s implement the custom error type and return it from our method.

```swift
//  NetworkImageOperation.swift

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws {
    throw Self.Error(.sessionError)
  }
}

extension NetworkImageOperation {
  struct Error : Swift.Error {
    enum Code {
      case sessionError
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

Command-U. Tests fail. We pass `Session` as generic parameter, but we don’t make any use of that parameter. Let’s update our implementation.

```swift
//  NetworkImageOperation.swift

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws {
    do {
      try await Session.data(for: request)
    } catch {
      throw Self.Error(
        .sessionError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Suppose our `Session` type returns valid binary data, but our `ImageHandler` type throws an error. We want to test that the output from `Session` became the input to `ImageHandler`. The output we “stubbed” will become the input we “spied”.

```swift
//  NetworkImageOperationTests.swift

extension NetworkImageOperationTestCase {
  func testImageHandlerError() async {
    SessionTestDouble.returnData = DataTestDouble()
    SessionTestDouble.returnResponse = HTTPURLResponseTestDouble()
    
    ImageHandlerTestDouble.returnImage = nil
    
    do {
      _ = try await NetworkImageOperationTestDouble.image(for: URLRequestTestDouble())
      XCTFail()
    } catch {
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertEqual(
        ImageHandlerTestDouble.parameterData,
        SessionTestDouble.returnData
      )
      XCTAssertIdentical(
        ImageHandlerTestDouble.parameterResponse,
        SessionTestDouble.returnResponse
      )
      
      if let error = try? XCTUnwrap(error as? NetworkImageOperationTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .imageHandlerError
        )
        if let underlying = try? XCTUnwrap(error.underlying as NSError?) {
          XCTAssertIdentical(
            underlying,
            ImageHandlerTestDouble.returnError
          )
        }
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s update our error with the new code and return it from our method.

```swift
//  NetworkImageOperation.swift

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws {
    do {
      try await Session.data(for: request)
    } catch {
      throw Self.Error(
        .sessionError,
        underlying: error
      )
    }
    
    throw Self.Error(.imageHandlerError)
  }
}

extension NetworkImageOperation {
  struct Error : Swift.Error {
    enum Code {
      case sessionError
      case imageHandlerError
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

Command-U. Tests fail. We are not making use of the `ImageHandler` generic parameter. Let’s update our implementation.

```swift
//  NetworkImageOperation.swift

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws {
    let (
      data,
      response
    ) = try await { () -> (
      Data,
      URLResponse
    ) in
      do {
        return try await Session.data(for: request)
      } catch {
        throw Self.Error(
          .sessionError,
          underlying: error
        )
      }
    }()
    
    do {
      try ImageHandler.image(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .imageHandlerError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Let’s assume our network request successfully serialized to an image. This will be our last test on this type.

```swift
//  NetworkImageOperationTests.swift

extension NetworkImageOperationTestCase {
  func testSuccess() async {
    SessionTestDouble.returnData = DataTestDouble()
    SessionTestDouble.returnResponse = HTTPURLResponseTestDouble()
    
    ImageHandlerTestDouble.returnImage = NSObject()
    
    do {
      let image = try await NetworkImageOperationTestDouble.image(for: URLRequestTestDouble())
      
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertEqual(
        ImageHandlerTestDouble.parameterData,
        SessionTestDouble.returnData
      )
      XCTAssertIdentical(
        ImageHandlerTestDouble.parameterResponse,
        SessionTestDouble.returnResponse
      )
      
      XCTAssertIdentical(
        image,
        ImageHandlerTestDouble.returnImage
      )
    } catch {
      XCTFail()
    }
  }
}
```

Command-U. Our compiler fails. Let’s update the return type of our method and return the image.

```swift
//  NetworkImageOperation.swift

extension NetworkImageOperation {
  static func image(for request: URLRequest) async throws -> ImageHandler.Image {
    let (
      data,
      response
    ) = try await { () -> (
      Data,
      URLResponse
    ) in
      do {
        return try await Session.data(for: request)
      } catch {
        throw Self.Error(
          .sessionError,
          underlying: error
        )
      }
    }()
    
    do {
      return try ImageHandler.image(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .imageHandlerError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. That does it for our networking types. We now have a small (but complete) set of types for asynchronously requesting JSON objects and images. We composed small types together and trusted in our tests.

> In iOS 15, Apple introduced the `AsyncImage` view for asynchronously displaying an image. Could we have used the `AsyncImage` view for displaying our data? Maybe. Did we waste our time building the `NetworkImageOperation` type to request an image from the network? Maybe not. The Apple documentation tells us the `AsyncImage` view “uses the shared `URLSession` instance”.[^1] That sounds like the approach in `NetworkImageOperation`. The difference is that `NetworkImageOperation` enables us to inject a dependency on a test-double type at compile-time; `AsyncImage` does not (as of this writing) offer any easy way to inject a test-double `URLSession`. When we build the views to display our data, we will see how a test-double `ImageOperation` type can help speed up our engineering velocity.

We are almost ready to start building views. Let’s see how we can use these last two operations to build the types we need to display data in front of customers.

[^1]: Apple Inc. [AsyncImage](https://developer.apple.com/documentation/swiftui/asyncimage).