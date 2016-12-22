# StoryboardIdentifiable

This protocol is providing us the following interface:

```swift
extension StoryboardIdentifiable where Self : UIViewController {
    public static var storyboardID: String { get }
    public static func from(storyboard: UIStoryboard) -> Self?
    public static func from(storyboard: StoryboardInstantiable) -> Self?
}
```

To conform it/implement it, we need to do the following:

1. Make our **view controller** `final`.

2. Conform `StoryboardIdentifiable`.

3. *Interface Build > Identity Inspector > Identity:*
    1. Enable `Use Storyboard ID` option.
    2. Set in `Storyboard ID` field the same name than the *view controller's* class name.

As result:

```swift
final class ViewController: UIViewController, StoryboardIdentifiable {
    // ..
}
```

So, in practice we can do something like:

```swift
if let vc = ViewController.from(storyboard: UIStoryboard(name: "Main", bundle: .main)) {
    // `vc` will be automatically inferred as `ViewController`'s type
}
```