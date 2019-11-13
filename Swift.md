## Swift
- Official Docs
  - [A Swift Tour](https://docs.swift.org/swift-book/GuidedTour/GuidedTour.html)
  - [REPL and Debugger](https://swift.org/lldb/#why-combine-the-repl-and-debugger)
- [Swift for JavaScript Developers](https://academy.realm.io/posts/swift-for-javascript-developers/)
- [Tutorial: A Javascript Developer’s Guide to Swift](https://www.codementor.io/swift/tutorial/tutorial-javascript-developers-guide-swift)

### Tutorials
- [SwiftUI First Look: Building a Simple Table View App](https://www.appcoda.com/swiftui-first-look/)
- [SwiftUI - Create List (TableView)](https://medium.com/swlh/swiftui-create-list-tableview-f3b5499523cf)
- [Navigation in SwiftUI](https://mecid.github.io/2019/07/17/navigation-in-swiftui/)

### HTTP

```swift
let url = URL(string: "http://www.stackoverflow.com")!

let task = URLSession.shared.dataTask(with: url) {(data, response, error) in
    guard let data = data else { return }
    print(String(data: data, encoding: .utf8)!)
}

task.resume()
```

- [How to Make HTTP Requests in Swift 3](https://www.twilio.com/blog/2017/08/how-to-make-http-requests-in-swift-3.html)
- GraphQL
    - [Getting started with GraphQL & Apollo on iOS](https://www.raywenderlich.com/595-getting-started-with-graphql-apollo-on-ios)
  - [Using GraphQL in iOS with Swift](https://medium.com/better-programming/using-graphql-in-ios-using-swift-d2144ed54e89)
  - [Lessons Learned Using GraphQL for iOS](https://medium.com/anchorage/lessons-learned-using-graphql-for-ios-235ae4841fa7)
- [How to create a Core Data fetch request using @FetchRequest](https://www.hackingwithswift.com/quick-start/swiftui/how-to-create-a-core-data-fetch-request-using-fetchrequest)

#### Libraries
- https://github.com/Alamofire/Alamofire
- https://bustoutsolutions.github.io/siesta/
- https://github.com/dduan/Just
- https://github.com/daltoniam/SwiftHTTP
- GraphQL
  - https://www.apollographql.com/docs/ios/
  - https://github.com/GraphQLSwift/Graphiti
  - https://github.com/remind101/AutoGraph
  - https://github.com/graphql-community/ApolloAlamofire
  - https://github.com/ZewoGraveyard/GraphQLResponder
  - https://github.com/lgaches/Kitura-GraphQL

### Server
- https://github.com/apple/swift-nio
- https://www.kitura.io/
- https://github.com/vapor/vapor

## MultipeerConnectivity
- [Docs](https://developer.apple.com/documentation/multipeerconnectivity)
- [Multipeer Connectivity](https://www.ralfebert.de/ios/tutorials/multipeer-connectivity/)

#### SQL
- [Server side Swift — Object-relational mapping (ORM)](https://medium.com/@mczachurski/server-side-swift-object-relational-mapping-orm-68879d9a1aa3)
- https://docs.vapor.codes/3.0/sql/getting-started/
- https://github.com/SwiftORM
- http://zeeql.io/
- https://github.com/PerfectlySoft/Perfect-CRUD

### Logging
- https://github.com/apple/swift-log

## SwiftUI

### articles
- [SwiftUI for React Native Developers](https://medium.com/@rorogadget/swiftui-for-react-native-developers-2072a21c22fb)
- https://github.com/Juanpe/About-SwiftUI
- [SwiftUI — How to setup a project](https://medium.com/flawless-app-stories/swiftui-getting-started-372389fff423)
- [Should you write your app in SwiftUI?](https://thatthinginswift.com/should-you-use-swiftui-in-your-app/)
- [Building watchOS App Interfaces with SwiftUI](https://developer.apple.com/documentation/watchkit/building_watchos_app_interfaces_with_swiftui)

### videos
- [Apple Developer](https://developer.apple.com/videos/all-videos/?q=swiftui)
- [SwiftUI Basics for Beginners (2019)](https://www.youtube.com/watch?v=IIDiqgdn2yo)

## Web
- https://www.alwaysrightinstitute.com/swiftwebui/
- https://swiftwasm.org/

## IoT
- https://github.com/uraimo/SwiftyGPIO
- https://swift-arm.com/