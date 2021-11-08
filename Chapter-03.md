With the `NetworkImageSource` type, we implemented a light-weight Objective-C wrapper around two stand-alone functions from Image I/O. From an engineering perspective, we could have put more work here to handle all our image serialization needs. Our approach (for this tutorial) will be to try and focus on Swift as much as possible. We needed Objective-C. We wrote a light-weight Objective-C wrapper. We can now make use of that wrapper back in Swift and finish our type to serialize images from binary data.

From the perspective of our new Swift type, we won’t really care if `NetworkImageSource` was originally implemented in Objective-C. We can still make it conform to a Swift protocol, we can still pass it as a generic parameter, and we can still inject a test-double in its place. There could be a risk that an engineer might subclass `NetworkImageSource` and pass in a broken implementation, but we will see a way (in Swift) to help defend against that in a subsequent chapter.

---

Add a new Swift file named `NetworkImageSerialization.swift`. Add this file to your `Albums` target and your `AlbumsTests` target. Let’s start with a simple protocol that we will need to inject a test-double type in place of the `NetworkImageSource` production type. We will need both of the methods we defined in Objective-C (Swift will bridge them to Swift methods for us).

```swift
//  NetworkImageSerialization.swift

import Foundation

protocol NetworkImageSerializationImageSource {
  associatedtype ImageSource
  associatedtype Image
  
  static func createImageSource(
    with: CFData,
    options: CFDictionary?
  ) -> ImageSource?
  
  static func createImage(
    with: ImageSource,
    at: Int,
    options: CFDictionary?
  ) -> Image?
}

extension NetworkImageSource : NetworkImageSerializationImageSource {
  
}
```

Remember our strategy for making use of associated types. For the purposes of defining this protocol (at this point in time), we don’t care so much what these types are; we would rather have the freedom to pass around arbitrary types once we have a test-double ready.

> If your compiler fails when trying to reference our Objective-C type from Swift, it could be a sign that your targets are not correctly configured. Both targets (`Albums` and `AlbumsTests`) should have set the path to `Albums-Bridging-Header.h` as the bridging header. Alternatively, you could define a different bridging header just for testing and expose your Objective-C headers through there. The “Importing Objective-C into Swift” article from Apple documents how to add a bridging header and configure your build settings to make use of that bridging header.[^1]

Let’s define the new type we plan to test. We will define our type to be generic and we will accept a generic parameter conforming to the protocol we just defined. Let’s also define the type method we will need (we will wait to define our implementation after we write our first test).

```swift
//  NetworkImageSerialization.swift

struct NetworkImageSerialization<ImageSource : NetworkImageSerializationImageSource> {
  static func image(with data: Data) throws -> ImageSource.Image {
    
  }
}
```

Similar to our approach for JSON serialization, we will take advantage of the associated type to define our return value through the generic parameter: when we pass in a production `NetworkImageSource` type, the associated type resolves to a `CGImage`.

> In Objective-C, the separation between interface and implementation is more formally defined than in Swift. In Objective-C, we can declare a type and declare methods on that type without touching its implementation; we can write the interface before we write our tests (and before we write our implementation). In Swift, we don’t have the same ability to define interfaces independent from implementations. While practicing “test-first” in its strictest form could mean always starting with tests that fail to compile (because your Swift types have not been defined), we can also choose to skip ahead just one step and define our types with as little implementation as possible (before writing our first test). Let experience be your guide.

Add a new Swift file named `NetworkImageSerializationTests.swift`. Add this file to your `AlbumsTests` target. We’re going to need a test-double type. Let’s build that and inject it in the type we need to test.


```swift
//  NetworkImageSerializationTests.swift

import XCTest

final class NetworkImageSerializationTestCase : XCTestCase {
  private typealias NetworkImageSerializationTestDouble = NetworkImageSerialization<ImageSourceTestDouble>
}

extension NetworkImageSerializationTestCase {
  private struct ImageSourceTestDouble : NetworkImageSerializationImageSource {
    static var imageSourceParameterData: CFData?
    static var imageSourceParameterOptions: CFDictionary?
    static var imageSourceReturnImageSource: NSObject?
    
    static func createImageSource(
      with data: CFData,
      options: CFDictionary?
    ) -> NSObject? {
      self.imageSourceParameterData = data
      self.imageSourceParameterOptions = options
      return self.imageSourceReturnImageSource
    }
    
    static var imageParameterImageSource: NSObject?
    static var imageParameterIndex: Int?
    static var imageParameterOptions: CFDictionary?
    static var imageReturnImage: NSObject?
    
    static func createImage(
      with imageSource: NSObject,
      at index: Int,
      options: CFDictionary?
    ) -> NSObject? {
      self.imageParameterImageSource = imageSource
      self.imageParameterIndex = index
      self.imageParameterOptions = options
      return self.imageReturnImage
    }
  }
}
```

This pattern should look familiar from previous chapters. We are interested in testing a type (`NetworkImageSerialization`) with a dependency on another type (`NetworkImageSource`) that has already been tested. We don’t need (or want) to write more tests to confirm that `NetworkImageSource` is behaving correctly; those tests already exist. We will assume `NetworkImageSource` is behaving correctly; we spy on the parameters going in and stub the values going out of a test-double. We then inject that test-double back in the original type we intended to test. Rather than spy and stub all of the exact same types as our production implementation, we can make use of associated types to help make our life simpler for testing. Rather than go to the trouble of building a production `CGImageSource` and `CGImage` for testing, we just build a simple (and cheap) `NSObject`.

We defined some new type variables. Let’s remember to clean those up after every test.


```swift
//  NetworkImageSerializationTests.swift

extension NetworkImageSerializationTestCase {
  override func tearDown() {
    ImageSourceTestDouble.imageSourceParameterData = nil
    ImageSourceTestDouble.imageSourceParameterOptions = nil
    ImageSourceTestDouble.imageSourceReturnImageSource = nil
    
    ImageSourceTestDouble.imageParameterImageSource = nil
    ImageSourceTestDouble.imageParameterIndex = nil
    ImageSourceTestDouble.imageParameterOptions = nil
    ImageSourceTestDouble.imageReturnImage = nil
  }
}
```

Let’s write our first test. Our goal for this new type will be to pipe our two Image I/O functions together: the output from the first function becomes the input to the second function. Let’s begin with testing what happens when the first method fails to produce any output (we fail to produce an image source).

```swift
//  NetworkImageSerializationTests.swift

extension NetworkImageSerializationTestCase {
  func testImageSourceError() {
    ImageSourceTestDouble.imageSourceReturnImageSource = nil
    
    ImageSourceTestDouble.imageReturnImage = nil
    
    XCTAssertThrowsError(
      try NetworkImageSerializationTestDouble.image(with: DataTestDouble())
    ) { error in
      XCTAssertEqual(
        ImageSourceTestDouble.imageSourceParameterData as Data?,
        DataTestDouble()
      )
      XCTAssertNil(ImageSourceTestDouble.imageSourceParameterOptions)
      
      XCTAssertNil(ImageSourceTestDouble.imageParameterImageSource)
      XCTAssertNil(ImageSourceTestDouble.imageParameterIndex)
      XCTAssertNil(ImageSourceTestDouble.imageParameterOptions)

      if let error = try? XCTUnwrap(error as? NetworkImageSerializationTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .imageSourceError
        )
        XCTAssertNil(error.underlying)
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s start with a simple implementation and a custom error type.

```swift
//  NetworkImageSerializationTests.swift

struct NetworkImageSerialization<ImageSource : NetworkImageSerializationImageSource> {
  static func image(with data: Data) throws -> ImageSource.Image {
    throw Self.Error(.imageSourceError)
  }
}

extension NetworkImageSerialization {
  struct Error : Swift.Error {
    enum Code {
      case imageSourceError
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

Command-U. Tests fail. Our `ImageSourceTestDouble` did not receive any binary data. Let’s update our implementation.

```swift
//  NetworkImageSerialization.swift

struct NetworkImageSerialization<ImageSource : NetworkImageSerializationImageSource> {
  static func image(with data: Data) throws -> ImageSource.Image {
    let imageSource = ImageSource.createImageSource(
      with: data as CFData,
      options: nil
    )
    throw Self.Error(.imageSourceError)
  }
}
```

Command-U. Tests pass. Let’s test for when our first method returns a valid image source, but our second method fails to return a valid image. Remember, our goal is to test that our production type passes the return value from our first Image I/O function as the parameter to our second Image I/O function. Let’s define this behavior.

```swift
//  NetworkImageSerializationTests.swift

extension NetworkImageSerializationTestCase {
  func testImageError() {
    ImageSourceTestDouble.imageSourceReturnImageSource = NSObject()
    
    ImageSourceTestDouble.imageReturnImage = nil
    
    XCTAssertThrowsError(
      try NetworkImageSerializationTestDouble.image(with: DataTestDouble())
    ) { error in
      XCTAssertEqual(
        ImageSourceTestDouble.imageSourceParameterData as Data?,
        DataTestDouble()
      )
      XCTAssertNil(ImageSourceTestDouble.imageSourceParameterOptions)
      
      XCTAssertIdentical(
        ImageSourceTestDouble.imageParameterImageSource,
        ImageSourceTestDouble.imageSourceReturnImageSource
      )
      XCTAssertEqual(
        ImageSourceTestDouble.imageParameterIndex,
        0
      )
      XCTAssertNil(ImageSourceTestDouble.imageSourceParameterOptions)

      if let error = try? XCTUnwrap(error as? NetworkImageSerializationTestDouble.Error) {
        XCTAssertEqual(
          error.code,
          .imageError
        )
        XCTAssertNil(error.underlying)
      }
    }
  }
}
```

Command-U. Our compiler fails. Let’s update our error type with the missing code.

```swift
//  NetworkImageSerialization.swift

extension NetworkImageSerialization {
  struct Error : Swift.Error {
    enum Code {
      case imageSourceError
      case imageError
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

Command-U. Tests fail. Let’s update our implementation.

```swift
//  NetworkImageSerialization.swift

struct NetworkImageSerialization<ImageSource : NetworkImageSerializationImageSource> {
  static func image(with data: Data) throws -> ImageSource.Image {
    guard
      let imageSource = ImageSource.createImageSource(
        with: data as CFData,
        options: nil
      )
    else {
      throw Self.Error(.imageSourceError)
    }
    let image = ImageSource.createImage(
      with: imageSource,
      at: 0,
      options: nil
    )
    throw Self.Error(.imageError)
  }
}
```

Command-U. Tests pass. Let’s write one more test. Let’s assume we now have a valid image from binary data. We want this image returned to us from Image I/O.

```swift
//  NetworkImageSerializationTests.swift

extension NetworkImageSerializationTestCase {
  func testSuccess() {
    ImageSourceTestDouble.imageSourceReturnImageSource = NSObject()
    
    ImageSourceTestDouble.imageReturnImage = NSObject()
    
    XCTAssertNoThrow(
      try {
        let image = try NetworkImageSerializationTestDouble.image(with: DataTestDouble())
        
        XCTAssertEqual(
          ImageSourceTestDouble.imageSourceParameterData as Data?,
          DataTestDouble()
        )
        XCTAssertNil(ImageSourceTestDouble.imageSourceParameterOptions)
        
        XCTAssertIdentical(
          ImageSourceTestDouble.imageParameterImageSource,
          ImageSourceTestDouble.imageSourceReturnImageSource
        )
        XCTAssertEqual(
          ImageSourceTestDouble.imageParameterIndex,
          0
        )
        XCTAssertNil(ImageSourceTestDouble.imageSourceParameterOptions)
        
        XCTAssertIdentical(
          image,
          ImageSourceTestDouble.imageReturnImage
        )
      }()
    )
  }
}
```

Command-U. Tests fail. We are still throwing an error instead of returning a valid image. Let’s update our implementation.

```swift
//  NetworkImageSerialization.swift

struct NetworkImageSerialization<ImageSource : NetworkImageSerializationImageSource> {
  static func image(with data: Data) throws -> ImageSource.Image {
    guard
      let imageSource = ImageSource.createImageSource(
        with: data as CFData,
        options: nil
      )
    else {
      throw Self.Error(.imageSourceError)
    }
    guard
      let image = ImageSource.createImage(
        with: imageSource,
        at: 0,
        options: nil
      )
    else {
      throw Self.Error(.imageError)
    }
    return image
  }
}
```

Command-U. Tests pass. Thanks to the tests from our previous chapter, we are now confident that this new method can correctly serialize images from binary data. In the previous version of our tutorial, we used `UIImage` and depended on UIKit for this functionality. We put in a little extra work, and we now have a new type that gives us a `CGImage`; we could now choose to deploy this same implementation to macOS. We also have the ability to implement much richer error handling (and reporting) than we received back from `UIImage`.

Now that we have a type ready to serialize images from binary data, let’s compose this together with our `NetworkDataHandler`. Similar to our strategy for JSON, we will build a new type that will correctly serialize images from a network response.

[^1]: Apple Inc. [Importing Objective-C into Swift](https://developer.apple.com/documentation/swift/imported_c_and_objective-c_apis/importing_objective-c_into_swift).