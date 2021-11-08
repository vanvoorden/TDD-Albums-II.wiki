We’re almost done. We have our view type for displaying a single `Album` instance and asynchronously requesting artwork. Let’s build the view type we need for asynchronously requesting those instances to display in a list.

Add a new Swift file named `AlbumsListView.swift`. Add this file to your `Albums` target. Similar to our last chapter, let’s begin by defining the type that will publish state to our view.

```swift
//  AlbumsListView.swift

import SwiftUI

@MainActor protocol AlbumsListViewModel : ObservableObject {
  var albums: Array<Album> { get }
  
  func requestAlbums() async throws
}

extension AlbumsListModel : AlbumsListViewModel where JSONOperation == NetworkJSONOperation<NetworkSession<Foundation.URLSession>, NetworkJSONHandler<NetworkDataHandler, Foundation.JSONSerialization>> {
  
}
```

Let’s define our view (and our generic parameters).

```swift
//  AlbumsListView.swift

struct AlbumsListView<ListViewModel : AlbumsListViewModel, ListRowViewModel : AlbumsListRowViewModel> : View {
  @ObservedObject private var model: ListViewModel
  
  init(model: ListViewModel) {
    self.model = model
  }
}
```

We’ll be using `PreviewProvider` to help us build our view (and see our progress). Let’s implement this along with two stub types for publishing state.

```swift
//  AlbumsListView.swift

struct AlbumsListView_Previews: PreviewProvider {
  
}

extension AlbumsListView_Previews {
  private final class ListModel : AlbumsListViewModel {
    @Published private(set) var albums = Array<Album>()
    
    func requestAlbums() async throws {
      self.albums = [
        Album(
          id: "Rubber Soul",
          artist: "Beatles",
          name: "Rubber Soul",
          image: "http://localhost/rubber-soul.jpeg"
        ),
        Album(
          id: "Pet Sounds",
          artist: "Beach Boys",
          name: "Pet Sounds",
          image: "http://localhost/pet-sounds.jpeg"
        ),
      ]
    }
  }
}

extension AlbumsListView_Previews {
  private final class ListRowModel : AlbumsListRowViewModel {
    let artist: String
    let name: String
    
    @Published private(set) var image: CGImage?
    
    init(album: Album) {
      self.artist = album.artist
      self.name = album.name
    }
    
    func requestImage() async throws {
      if let context = CGContext(
        data: nil,
        width: 256,
        height: 256,
        bitsPerComponent: 8,
        bytesPerRow: 0,
        space: CGColorSpaceCreateDeviceRGB(),
        bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue
      ) {
        context.setFillColor(
          red: 0.5,
          green: 0.5,
          blue: 0.5,
          alpha: 1
        )
        context.fill(
          CGRect(
            x: 0,
            y: 0,
            width: 256,
            height: 256
          )
        )
        self.image = context.makeImage()
      }
    }
  }
}

extension AlbumsListView_Previews {
  static var previews: some View {
    AlbumsListView<ListModel, ListRowModel>(
      model: ListModel()
    )
  }
}
```

Xcode Canvas fails to build. All we need is to finish building our view.

```swift
//  AlbumsListView.swift

extension AlbumsListView {
  var body: some View {
    List(
      self.model.albums
    ) { album in
      AlbumsListRowView<ListRowViewModel>(
        model: ListRowViewModel(album: album)
      )
    }.listStyle(
      .plain
    )
  }
}
```

Xcode Canvas builds, but we don’t see anything. We need to add a `task` to make correct use of the `requestAlbums` method.

```swift
//  AlbumsListView.swift

extension AlbumsListView {
  var body: some View {
    List(
      self.model.albums
    ) { album in
      AlbumsListRowView<ListRowViewModel>(
        model: ListRowViewModel(album: album)
      )
    }.listStyle(
      .plain
    ).task {
      do {
        try await self.model.requestAlbums()
      } catch {
        print(error)
      }
    }
  }
}
```

Remember to enable Live Preview in Xcode Canvas. You should now see the list of `Album` instances displayed correctly (along with plain gray artwork).

> Similar to the last chapter, our stub types return successfully. You have the option of defining new stub types for throwing errors (and making use of those errors in your view).

That about does it. We have networking types. We have model types. We have view types. There’s just one missing piece. Let’s wrap this up with a real network request to the Apple server and watch our app in its final form.