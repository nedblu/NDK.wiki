# StoryboardInstantiable

This protocol is providing us the following interface:

```swift
public protocol StoryboardInstantiable {
    public var name: String { get }
    public var instance: UIStoryboard { get }
}
```

The remarkable thing to point here is how this could be implemented taking advantage from `StoryboardIdentifiable` protocol.

Implementation example:

```swift
// Storyboard.swift

enum Storyboard: String {
    case main // -> means `Main.storyboard` file
}

extension Storyboard: StoryboardInstantiable {
    var name: String {
        return rawValue.capitalized // -> result: `Main`, the same string than the .storyboard file `Main.storyboard`
    }

    var instance: UIStoryboard {
        return UIStoryboard(storyboard: self)
    }
}
```

As result, we can instantiate *view controllers* as following:

```swift
if let vc = ViewController.from(storyboard: Storyboard.main) {
    // `vc` will be automatically inferred as `ViewController`'s type
}

if let vc = Storyboard.main.instance.viewController(ViewController.self) {
    // `vc` will be automatically inferred as `ViewController`'s type
}

if let vc = UIStoryboard(storyboard: Storyboard.main).viewController(ViewController.self) {
    // `vc` will be automatically inferred as `ViewController`'s type
}
```