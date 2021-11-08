Like a lot software out there, our user-interface will need to request JSON from the network before displaying content. We would like one type (and one method) that makes this an easy task for an engineer. We would like to pass a request and (asynchronously) receive a JSON object back. Let’s see how we can compose two of our previous types together to build what we need.

Add a new Swift file named `NetworkJSONOperation.swift` Add this file to your `Albums` target and your `AlbumsTests` target. Similar to the type we built to serialize a JSON object from binary data, our new type will compose two types together; the output from the first type becomes the input to the second type.

```swift
//  NetworkJSONOperation.swift

import Foundation

protocol NetworkJSONOperationSession {
  static func data(for: URLRequest) async throws -> (
    Data,
    URLResponse
  )
}

extension NetworkSession : NetworkJSONOperationSession where URLSession == Foundation.URLSession {
  
}

protocol NetworkJSONOperationJSONHandler {
  associatedtype JSON
  
  static func json(
    with: Data,
    response: URLResponse
  ) throws -> JSON
}

extension NetworkJSONHandler : NetworkJSONOperationJSONHandler where DataHandler == NetworkDataHandler, JSONSerialization == Foundation.JSONSerialization {

}
```

Remember our strategy with the `where` clause constraint on extensions. We express that `NetworkSession` conforms to `NetworkJSONOperationSession` only if the `URLSession` generic parameter is `Foundation.URLSession`. We say that `NetworkJSONHandler` conforms to `NetworkJSONOperationJSONHandler` only if the `DataHandler` generic parameter is `NetworkDataHandler` and the `JSONSerialization` generic parameter is `Foundation.JSONSerialization`.

Let’s define the type (and the method) we plan to test.

```swift
//  NetworkJSONOperation.swift

struct NetworkJSONOperation<
  Session : NetworkJSONOperationSession,
  JSONHandler : NetworkJSONOperationJSONHandler
> {
  
}

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws {
    
  }
}
```

Add a new Swift file named `NetworkJSONOperationTests.swift`. Add this file to your `AlbumsTests` target. Let’s define the two test-double types we will plan to inject.

```swift
//  NetworkJSONOperationTests.swift

import XCTest

final class NetworkJSONOperationTestCase : XCTestCase {
  private typealias NetworkJSONOperationTestDouble = NetworkJSONOperation<SessionTestDouble, JSONHandlerTestDouble>
}

extension NetworkJSONOperationTestCase {
  private struct SessionTestDouble : NetworkJSONOperationSession {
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

extension NetworkJSONOperationTestCase {
  private struct JSONHandlerTestDouble : NetworkJSONOperationJSONHandler {
    static var parameterData: Data?
    static var parameterResponse: URLResponse?
    static var returnJSON: NSObject?
    static let returnError = NSErrorTestDouble()
    
    static func json(
      with data: Data,
      response: URLResponse
    ) throws -> NSObject {
      self.parameterData = data
      self.parameterResponse = response
      guard
        let returnJSON = self.returnJSON
      else {
        throw self.returnError
      }
      return returnJSON
    }
  }
}
```

Let’s add the `tearDown` method to give every test a consistent state.

```swift
//  NetworkJSONOperationTests.swift

extension NetworkJSONOperationTestCase {
  override func tearDown() {
    SessionTestDouble.parameterRequest = nil
    SessionTestDouble.returnData = nil
    SessionTestDouble.returnResponse = nil
    
    JSONHandlerTestDouble.parameterData = nil
    JSONHandlerTestDouble.parameterResponse = nil
    JSONHandlerTestDouble.returnJSON = nil
  }
}
```

Let’s implement our first test. Let’s assume our `Session` type throws an error: no binary data was returned (which should imply that no JSON object was returned).

```swift
//  NetworkJSONOperationTests.swift

extension NetworkJSONOperationTestCase {
  func testSessionError() async {
    SessionTestDouble.returnData = nil
    SessionTestDouble.returnResponse = nil
    
    JSONHandlerTestDouble.returnJSON = nil
    
    do {
      _ = try await NetworkJSONOperationTestDouble.json(for: URLRequestTestDouble())
      XCTFail()
    } catch {
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertNil(JSONHandlerTestDouble.parameterData)
      XCTAssertNil(JSONHandlerTestDouble.parameterResponse)
      
      if let error = try? XCTUnwrap(error as? NetworkJSONOperationTestDouble.Error) {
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
//  NetworkJSONOperation.swift

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws {
    throw Self.Error(.sessionError)
  }
}

extension NetworkJSONOperation {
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

Command-U. Tests fail. Let’s update our implementation to make correct use of the `Session` generic parameter.

```swift
//  NetworkJSONOperation.swift

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws {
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

Command-U. Tests pass. Let’s move on to our next test. Let’s assume our `Session` type returns valid binary data (and passes the data and response to `JSONHandler`), but our `JSONHandler` type throws an error.

```swift
//  NetworkJSONOperationTests.swift

extension NetworkJSONOperationTestCase {
  func testJSONHandlerError() async {
    SessionTestDouble.returnData = DataTestDouble()
    SessionTestDouble.returnResponse = HTTPURLResponseTestDouble()
    
    JSONHandlerTestDouble.returnJSON = nil
    
    do {
      _ = try await NetworkJSONOperationTestDouble.json(for: URLRequestTestDouble())
      XCTFail()
    } catch {
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertEqual(
        JSONHandlerTestDouble.parameterData,
        SessionTestDouble.returnData
      )
      XCTAssertIdentical(
        JSONHandlerTestDouble.parameterResponse,
        SessionTestDouble.returnResponse
      )
      
      if let error = try? XCTUnwrap(error as? NetworkJSONOperationTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .jsonHandlerError
        )
        if let underlying = try? XCTUnwrap(error.underlying as NSError?) {
          XCTAssertIdentical(
            underlying,
            JSONHandlerTestDouble.returnError
          )
        }
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s update our error with the new code and return it from our method.

```swift
//  NetworkJSONOperation.swift

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws {
    do {
      try await Session.data(for: request)
    } catch {
      throw Self.Error(
        .sessionError,
        underlying: error
      )
    }
    
    throw Self.Error(.jsonHandlerError)
  }
}

extension NetworkJSONOperation {
  struct Error : Swift.Error {
    enum Code {
      case sessionError
      case jsonHandlerError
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

Command-U. Tests fail. Let’s update our implementation to make correct use of the `JSONHandler` generic parameter.

```swift
//  NetworkJSONOperation.swift

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws {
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
      try JSONHandler.json(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .jsonHandlerError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Let’s go ahead and write our last test. Let’s assume our network request successfully serialized to a JSON object.

```swift
//  NetworkJSONOperationTests.swift

extension NetworkJSONOperationTestCase {
  func testSuccess() async {
    SessionTestDouble.returnData = DataTestDouble()
    SessionTestDouble.returnResponse = HTTPURLResponseTestDouble()
    
    JSONHandlerTestDouble.returnJSON = NSObject()
    
    do {
      let json = try await NetworkJSONOperationTestDouble.json(for: URLRequestTestDouble())
      
      XCTAssertEqual(
        SessionTestDouble.parameterRequest,
        URLRequestTestDouble()
      )
      
      XCTAssertEqual(
        JSONHandlerTestDouble.parameterData,
        SessionTestDouble.returnData
      )
      XCTAssertIdentical(
        JSONHandlerTestDouble.parameterResponse,
        SessionTestDouble.returnResponse
      )
      
      XCTAssertIdentical(
        json,
        JSONHandlerTestDouble.returnJSON
      )
    } catch {
      XCTFail()
    }
  }
}
```

Command-U. Our compiler fails. Let’s update the return type of our method and return the JSON object.

```swift
//  NetworkJSONOperation.swift

extension NetworkJSONOperation {
  static func json(for request: URLRequest) async throws -> JSONHandler.JSON {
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
      return try JSONHandler.json(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .jsonHandlerError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Our new type will fetch a JSON object asynchronously with just one method. It’s worth reflecting on all the different types we made use of to do all this work in “just one method”.

* We built `NetworkDataHandler`.
* We made use of `NetworkDataHandler` and `JSONSerialization` to build `NetworkJSONHandler`.
* We made use of `URLSession` to build `NetworkSession`.
* We made use of `NetworkSession` and `NetworkJSONHandler` to build `NetworkJSONOperation`.

The types we built came with tests. The types from Apple we assume behave correctly. While we have not written very many tests (about three tests for every production method), our use of dependency-injection (and test-doubles) helps us feel confident we can build simple types that do complex things by composing simple types that do simple things. When we compose simple types we feel confident behave correctly, we can do complex things confidently.