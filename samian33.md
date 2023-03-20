# Welcome to Swift Blade SDK
Swift Blade is Swift library that allows developers to interact with Hedera Hashgraph and Ethereum smart contracts from within a Swift based app such as iOS. It provides a set of methods such as creating accouts, checking balances, trasfering tokens, calling smart contracts, and more.

Overall, the "swift-blade" repository provides a solid foundation for building server-side applications with Swift. With its use of Vapor and Blade, it provides a modern and flexible framework for building web applications that can be easily extended and customized.

# Getting Started:

## Requirements

- Swift v5.3+
- iOS 10+ (2016)

## Install

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/Blade-Labs/swift-blade.git", from: "0.1.0")
]
```

> **Note:**
> See ["Adding Package Dependencies to Your App"](https://developer.apple.com/documentation/swift_packages/adding_package_dependencies_to_your_app) for help on adding a swift package to your project.


##

## Usage

```swift
import SwiftBlade

SwiftBlade.shared.initialize(apiKey: "API_KEY", network: .TESTNET) {
  // ready to use SwiftBlade
  print("init complete")
}

// Get balance by hedera id
SwiftBlade.shared.getBalance(addressTextField.text!) { (result, error) in
  print(result)
}

```

## Importing Libraries
```swift
import WebKit
import os
import Alamofire
import BigInt
```


## Inintialization 

MARK: - It's init time 🎬
Initialization of Swift blade

- Parameters:
- apiKey: api key given by Blade tea
- network: .TESTNET or .MAINNET
- completion: completion closure that will be executed after webview is fully loaded and rendered.

```swift
public func initialize(apiKey: String, dAppCode: String, network: HederaNetwork , completion: @escaping () -> Void = { }) {
    guard !webViewInitialized else {
        print("Error while doing double init of SwiftBlade")
        fatalError()
    }
    // Setting up all required properties
    self.initCompletion = completion
    self.apiKey = apiKey
    self.dAppCode = dAppCode
    self.network = network

    // Setting up and loading webview
    self.webView.navigationDelegate = self
    if let url = Bundle.module.url(forResource: "index", withExtension: "html") {
        self.webView.loadFileURL(url, allowingReadAccessTo: url.deletingLastPathComponent())
    }
    let contentController = self.webView.configuration.userContentController
    contentController.add(self, name: "bladeMessageHandler")
}
```




## License
Swift Blade SDK is Open Source software released under the Apache 2.0 license.