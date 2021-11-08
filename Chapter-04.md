Now that we have a type for serializing images from binary data, we can follow the same pattern we did with JSON serialization. We will compose two types together: the first type will check if our network response is valid, and the second type will serialize valid binary data to an image. You should be recognizing some familiar patterns here. We start with small types that perform small tasks. We then compose those small types together to perform more complex tasks. We test our small types, but we avoid duplicating those same tests when we depend on that work for more complex tasks; we inject test-doubles (to spy and stub) instead of testing the same thing twice.

Add a new Swift file named `NetworkImageHandler.swift`. Add this file to your `Albums` target and your `AlbumsTests` target. We will start with the two protocols to formalize the interface of the two types we will need to compose together.

```swift
//  NetworkImageHandler.swift

import Foundation

protocol NetworkImageHandlerDataHandler {
  static func data(
    with: Data,
    response: URLResponse
  ) throws -> Data
}

extension NetworkDataHandler : NetworkImageHandlerDataHandler {
  
}

protocol NetworkImageHandlerImageSerialization {
  associatedtype Image
  
  static func image(with: Data) throws -> Image
}

extension NetworkImageSerialization : NetworkImageHandlerImageSerialization {
  
}
```

Let’s declare the type (and method) we are going to be testing.

```swift
//  NetworkImageHandler.swift

struct NetworkImageHandler<
  DataHandler : NetworkImageHandlerDataHandler,
  ImageSerialization : NetworkImageHandlerImageSerialization
> {
  
}

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    
  }
}
```

Add a new Swift file named `NetworkImageHandlerTests.swift`. Add this file to your `AlbumsTests` target. Let’s begin with the two test-double types we will need to inject.

```swift
//  NetworkImageHandlerTests.swift

import XCTest

final class NetworkImageHandlerTestCase : XCTestCase {
  private typealias NetworkImageHandlerTestDouble = NetworkImageHandler<DataHandlerTestDouble, ImageSerializationTestDouble>
}

extension NetworkImageHandlerTestCase {
  private struct DataHandlerTestDouble : NetworkImageHandlerDataHandler {
    static var parameterData: Data?
    static var parameterResponse: URLResponse?
    static var returnData: Data?
    static let returnError = NSErrorTestDouble()
    
    static func data(
      with data: Data,
      response: URLResponse
    ) throws -> Data {
      self.parameterData = data
      self.parameterResponse = response
      guard
        let returnData = self.returnData
      else {
        throw self.returnError
      }
      return returnData
    }
  }
}

extension NetworkImageHandlerTestCase {
  private struct ImageSerializationTestDouble : NetworkImageHandlerImageSerialization {
    static var parameterData: Data?
    static var returnImage: NSObject?
    static let returnError = NSErrorTestDouble()
    
    static func image(with data: Data) throws -> NSObject {
      self.parameterData = data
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

This looks familiar. We have two different types we want to inject test-double versions of. We spy on the parameters going in; we stub the values going out. We are writing to type variables. Let’s remember to clean those up after every test.

```swift
//  NetworkImageHandlerTests.swift

extension NetworkImageHandlerTestCase {
  override func tearDown() {
    DataHandlerTestDouble.parameterData = nil
    DataHandlerTestDouble.parameterResponse = nil
    DataHandlerTestDouble.returnData = nil
    
    ImageSerializationTestDouble.parameterData = nil
    ImageSerializationTestDouble.returnImage = nil
  }
}
```

Let’s write our first test. We’ll follow a similar pattern from when we tested `NetworkJSONHandler`. Let’s start with testing a network response with a media-type that would indicate this was not an image.

```swift
//  NetworkImageHandlerTests.swift

extension NetworkImageHandlerTestCase {
  func testMimeTypeError() {
    DataHandlerTestDouble.returnData = nil
    
    ImageSerializationTestDouble.returnImage = nil
    
    let response = HTTPURLResponseTestDouble(headerFields: ["CONTENT-TYPE": "TEXT/JAVASCRIPT"])
    
    XCTAssertThrowsError(
      try NetworkImageHandlerTestDouble.image(
        with: DataTestDouble(),
        response: response
      )
    ) { error in
      XCTAssertNil(DataHandlerTestDouble.parameterData)
      XCTAssertNil(DataHandlerTestDouble.parameterResponse)
      
      XCTAssertNil(ImageSerializationTestDouble.parameterData)
      
      if let error = try? XCTUnwrap(error as? NetworkImageHandlerTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .mimeTypeError
        )
        XCTAssertNil(error.underlying)
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s build this custom error and throw it from our method.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    throw Self.Error(.mimeTypeError)
  }
}

extension NetworkImageHandler {
  struct Error : Swift.Error {
    enum Code {
      case mimeTypeError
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

Command-U. Tests pass. Let’s write our next test. We will assume that our media-type is valid, but our `DataHandler` type threw an error.

```swift
//  NetworkImageHandlerTests.swift

extension NetworkImageHandlerTestCase {
  func testDataHandlerError() {
    DataHandlerTestDouble.returnData = nil
    
    ImageSerializationTestDouble.returnImage = nil
    
    let response = HTTPURLResponseTestDouble(headerFields: ["CONTENT-TYPE": "IMAGE/PNG"])
    
    XCTAssertThrowsError(
      try NetworkImageHandlerTestDouble.image(
        with: DataTestDouble(),
        response: response
      )
    ) { error in
      XCTAssertEqual(
        DataHandlerTestDouble.parameterData,
        DataTestDouble()
      )
      XCTAssertIdentical(
        DataHandlerTestDouble.parameterResponse,
        response
      )
      
      XCTAssertNil(ImageSerializationTestDouble.parameterData)
      
      if let error = try? XCTUnwrap(error as? NetworkImageHandlerTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .dataHandlerError
        )
        if let underlying = try? XCTUnwrap(error.underlying as NSError?) {
          XCTAssertIdentical(
            underlying,
            DataHandlerTestDouble.returnError
          )
        }
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s add this new error code and return it from our method.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    guard
      let mimeType = response.mimeType?.lowercased(),
      mimeType == "image/png"
    else {
      throw Self.Error(.mimeTypeError)
    }
    throw Self.Error(.dataHandlerError)
  }
}

extension NetworkImageHandler {
  struct Error : Swift.Error {
    enum Code {
      case mimeTypeError
      case dataHandlerError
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

Command-U. Tests fail. We are throwing the correct error, but we need to update our implementation to make use of the `DataHandler` type.

> Our use of the `image/png` media-type is not arbitrary; as of this writing, this matches the type returned from the Apple server. If you would like this type to handle multiple media-types (that represent an image), you can choose to test (and implement) them here.

Let’s make sure we pass the `data` and `response` correctly to our `DataHandler`. Since we injected a test-double, we will spy and stub to verify that our production type is making correct use of this type.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    guard
      let mimeType = response.mimeType?.lowercased(),
      mimeType == "image/png"
    else {
      throw Self.Error(.mimeTypeError)
    }
    
    do {
      try DataHandler.data(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .dataHandlerError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. We’ve verified that our production type is making correct use of the `DataHandler` type we injected. Let’s try and verify that our production type is making correct use of the `ImageSerialization` type. Let’s begin with testing for a valid binary data, but an invalid image.

```swift
//  NetworkImageHandlerTests.swift

extension NetworkImageHandlerTestCase {
  func testImageSerializationError() {
    DataHandlerTestDouble.returnData = DataTestDouble()
    
    ImageSerializationTestDouble.returnImage = nil
    
    let response = HTTPURLResponseTestDouble(headerFields: ["CONTENT-TYPE": "IMAGE/PNG"])
    
    XCTAssertThrowsError(
      try NetworkImageHandlerTestDouble.image(
        with: DataTestDouble(),
        response: response
      )
    ) { error in
      XCTAssertEqual(
        DataHandlerTestDouble.parameterData,
        DataTestDouble()
      )
      XCTAssertIdentical(
        DataHandlerTestDouble.parameterResponse,
        response
      )
      
      XCTAssertEqual(
        ImageSerializationTestDouble.parameterData,
        DataHandlerTestDouble.returnData
      )
      
      if let error = try? XCTUnwrap(error as? NetworkImageHandlerTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .imageSerializationError
        )
        if let underlying = try? XCTUnwrap(error.underlying as NSError?) {
          XCTAssertIdentical(
            underlying,
            ImageSerializationTestDouble.returnError
          )
        }
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s add the new error code and return it from our method.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    guard
      let mimeType = response.mimeType?.lowercased(),
      mimeType == "image/png"
    else {
      throw Self.Error(.mimeTypeError)
    }
    
    do {
      try DataHandler.data(
        with: data,
        response: response
      )
    } catch {
      throw Self.Error(
        .dataHandlerError,
        underlying: error
      )
    }
    
    throw Self.Error(.imageSerializationError)
  }
}

extension NetworkImageHandler {
  struct Error : Swift.Error {
    enum Code {
      case mimeTypeError
      case dataHandlerError
      case imageSerializationError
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

Command-U. Tests fail. We are not making correct use of our `ImageSerialization` type. Let’s pass down the `data` and correctly make use of the error that was thrown.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws {
    guard
      let mimeType = response.mimeType?.lowercased(),
      mimeType == "image/png"
    else {
      throw Self.Error(.mimeTypeError)
    }
    
    let data = try { () -> Data in
      do {
        return try DataHandler.data(
          with: data,
          response: response
        )
      } catch {
        throw Self.Error(
          .dataHandlerError,
          underlying: error
        )
      }
    }()
    
    do {
      try ImageSerialization.image(with: data)
    } catch {
      throw Self.Error(
        .imageSerializationError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Let’s add one more test for a valid binary data and a valid image. This represents a successful image serialization.

```swift
//  NetworkImageHandlerTests.swift

extension NetworkImageHandlerTestCase {
  func testSuccess() {
    DataHandlerTestDouble.returnData = DataTestDouble()
    
    ImageSerializationTestDouble.returnImage = NSObject()
    
    let response = HTTPURLResponseTestDouble(headerFields: ["CONTENT-TYPE": "IMAGE/PNG"])
    
    XCTAssertNoThrow(
      try {
        let image = try NetworkImageHandlerTestDouble.image(
          with: DataTestDouble(),
          response: response
        )
        
        XCTAssertEqual(
          DataHandlerTestDouble.parameterData,
          DataTestDouble()
        )
        XCTAssertIdentical(
          DataHandlerTestDouble.parameterResponse,
          response
        )
        
        XCTAssertEqual(
          ImageSerializationTestDouble.parameterData,
          DataHandlerTestDouble.returnData
        )
        
        XCTAssertIdentical(
          image,
          ImageSerializationTestDouble.returnImage
        )
      }()
    )
  }
}
```

Command-U. Tests fail. Let’s update our method to return a value of the associated type defined by our `ImageSerialization` type.

```swift
//  NetworkImageHandler.swift

extension NetworkImageHandler {
  static func image(
    with data: Data,
    response: URLResponse
  ) throws -> ImageSerialization.Image {
    guard
      let mimeType = response.mimeType?.lowercased(),
      mimeType == "image/png"
    else {
      throw Self.Error(.mimeTypeError)
    }
    
    let data = try { () -> Data in
      do {
        return try DataHandler.data(
          with: data,
          response: response
        )
      } catch {
        throw Self.Error(
          .dataHandlerError,
          underlying: error
        )
      }
    }()
    
    do {
      return try ImageSerialization.image(with: data)
    } catch {
      throw Self.Error(
        .imageSerializationError,
        underlying: error
      )
    }
  }
}
```

Command-U. Tests pass. Let’s add one small detail before we move on. You noticed that we declared our `NetworkImageSerialization` type as conforming to the `NetworkImageHandlerImageSerialization` protocol. This enables us to pass `NetworkImageSerialization` as a generic parameter to `NetworkImageHandler`.

```swift
typealias NetworkImageHandlerTypeAlias = NetworkImageHandler<NetworkDataHandler, NetworkImageSerialization<NetworkImageSource>>
```

Our `NetworkImageSource` type was defined in Objective-C. It’s not a struct; it’s a class. Suppose an engineer were to subclass `NetworkImageSource`. Should they be allowed to pass in that subclass as a generic parameter?

```swift
final class NetworkImageSourceSubclass : NetworkImageSource {
  
}

typealias NetworkImageHandlerTypeAlias = NetworkImageHandler<NetworkDataHandler, NetworkImageSerialization<NetworkImageSourceSubclass>>
```

This could be dangerous. We’ve tested our production `NetworkImageSource` type, but we have no (easy) way of writing tests for types that don’t exist.

Suppose an engineer were to define an entirely new type that conformed to the `NetworkImageSerializationImageSource` and passed this new type as a generic parameter.

```swift
struct NetworkImageSourceEmpty : NetworkImageSerializationImageSource {
  static func createImageSource(
    with: CFData,
    options: CFDictionary?
  ) -> Any? {
    return nil
  }
  
  static func createImage(
    with: Any,
    at: Int,
    options: CFDictionary?
  ) -> Any? {
    return nil
  }
}

typealias NetworkImageHandlerTypeAlias = NetworkImageHandler<NetworkDataHandler, NetworkImageSerialization<NetworkImageSourceEmpty>>
```

This could (also) be dangerous. While we could (probably) never do anything to prevent every single engineer from breaking our types, we can take advantage of the Swift `where` clause to help make this a little more secure.

```swift
//  NetworkImageHandler.swift

extension NetworkImageSerialization : NetworkImageHandlerImageSerialization where ImageSource == NetworkImageSource {
  
}
```

We formalize this to Swift by declaring that when a `NetworkImageSerialization` type is passed as a generic parameter to `NetworkImageHandler`, the `ImageSource` (that was passed as a generic parameter to the `NetworkImageSerialization` type) must be a `NetworkImageSource`. A subclass of `NetworkImageSource` (or a different type conforming to the `NetworkImageSerializationImageSource` protocol) would cause a compiler error.

We still have the option to inject a test-double version of `NetworkImageSource` when we test our `NetworkImageSerialization` type; this constraint helps us write safer code when we define types that depend on `NetworkImageSerialization`.