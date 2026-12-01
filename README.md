<div align="center">
  <a href="https://www.storyblok.com?utm_source=github.com&utm_medium=readme&utm_campaign=storyblok-swift" align="center">
    <img src="images/github-banner.png" alt="Storyblok Logo">
  </a>
  <h1 align="center">Storyblok Swift</h1>
  <p align="center">
    Welcome to Storyblok's repository for all things Swift, including iOS, macOS, tvOS and watchOS.
  </p>
</div>

<p align="center">
  <a href="https://storyblok.com/join-discord">
    <img src="https://img.shields.io/discord/700316478792138842?label=Join%20Our%20Discord%20Community&style=appveyor&logo=discord&color=8d60ff">
  </a>
  <a href="https://twitter.com/intent/follow?screen_name=storyblok">
    <img src="https://img.shields.io/badge/Follow-%40storyblok-8d60ff?style=appveyor&logo=twitter" alt="Follow @Storyblok" />
  </a>
  <a href="https://app.storyblok.com/#!/signup?utm_source=github.com&utm_medium=readme&utm_campaign=monoblok">
    <img src="https://img.shields.io/badge/Try%20Storyblok-Free-8d60ff?style=appveyor&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAB4AAAAeCAYAAAA7MK6iAAAABGdBTUEAALGPC/xhBQAAADhlWElmTU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAAqACAAQAAAABAAAAHqADAAQAAAABAAAAHgAAAADpiRU/AAACRElEQVRIDWNgGGmAEd3D3Js3LPrP8D8WXZwSPiMjw6qvPoHhyGYwIXNAbGpbCjbzP0MYuj0YFqMroBV/wCxmIeSju64eDNzMBJUxvP/9i2Hnq5cM1devMnz984eQsQwETeRhYWHgIcJiXqC6VHlFBjUeXgav40cIWkz1oLYXFmGwFBImaDFBHyObcOzdW4aSq5eRhRiE2dgYlpuYoYSKJi8vw3GgWnyAJIs/AuPu4scPGObd/fqVQZ+PHy7+6udPOBsXgySLDfn5GRYYmaKYJcXBgWLpsx8/GPa8foWiBhuHJIsl2DkYQqWksZkDFgP5PObcKYYff//iVAOTIDlx/QPqRMb/YSYBaWlOToZIaVkGZmAZSQiQ5OPtwHwacuo4iplMQEu6tXUZMhSUGDiYmBjylFQYvv/7x9B04xqKOnQOyT5GN+Df//8M59ASXKyMHLoyDD5JPtbj42OYrm+EYgg70JfuYuIoYmLs7AwMjIzA+uY/zjAnyWJpDk6GOFnCvrn86SOwmsNtKciVFAc1ileBHFDC67lzG10Yg0+SjzF0ownsf/OaofvOLYaDQJoQIGix94ljv1gIZI8Pv38zPvj2lQWYf3HGKbpDCFp85v07NnRN1OBTPY6JdRSGxcCw2k6sZuLVMZ5AV4s1TozPnGGFKbz+/PE7IJsHmC//MDMyhXBw8e6FyRFLv3Z0/IKuFqvFyIqAzd1PwBzJw8jAGPfVx38JshwlbIygxmYY43/GQmpais0ODDHuzevLMARHBcgIAQAbOJHZW0/EyQAAAABJRU5ErkJggg==" alt="Follow @Storyblok" />
  </a>
</p>

## What is Storyblok?

[Storyblok](https://www.storyblok.com) is a headless content management system (CMS) that empowers developers and content creators. It provides a visual editor for content teams while giving developers the flexibility to build with their preferred tech stack and deliver content through APIs to any platform or device.

## Getting started with Storyblok on Apple platforms

Follow the guide to learn how to fetch and render content, use a custom content model, and more:

https://www.storyblok.com/docs/guides/apple-platforms

## ✅ Requirements

- **Swift** 6.2 or later (Xcode 26 or later)
- **iOS** 17 or later
- **macOS**, **tvOS** and **watchOS**: the latest versions

CI runs the test suite on every platform with the latest Xcode and its simulators. iOS 17 was last checked by hand with version 2.0.0, on iOS 17.0 and 17.5 simulators.

`Package.swift` allows deployment back to iOS 16, macOS 13, tvOS 16 and watchOS 9, but those older versions aren't tested.

## 📦 Products

This package consists of the following libraries:

| Library                                                                                              | Description                                                                           |
|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| [URLSessionExtension](https://storyblok.github.io/storyblok-swift/documentation/urlsessionextension) | An extension to simplify calling Storyblok's APIs with URLSession                     |
| [StoryblokClient](https://storyblok.github.io/storyblok-swift/documentation/storyblokclient)         | A typed client for Storyblok's Content Delivery API with automatic relation resolution |
| [StoryblokUI](https://storyblok.github.io/storyblok-swift/documentation/storyblokui)                 | SwiftUI views for paged lists of stories and for rendering rich text                  |

## 📱 Samples

A runnable app, reading the same content from the same Storyblok space as the [Kotlin samples](https://github.com/storyblok/storyblok-kotlin#-samples):

| Sample                     | Description                                                                                                                    |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| [JetNews](Samples/JetNews) | Google's [JetNews](https://github.com/android/compose-samples/tree/main/JetNews) sample, rebuilt in SwiftUI to take its content from Storyblok |

## 📚 Examples

The [Examples](https://github.com/storyblok/storyblok-swift/tree/main/Examples) folder contains example Swift code snippets from [Storyblok's docs site](https://www.storyblok.com/docs) as executable unit tests for both the [Content Delivery API](https://www.storyblok.com/docs/api/content-delivery/v2) and the [Management API](https://www.storyblok.com/docs/api/management).

> [!TIP]
> You can run individual tests classes and functions via the play icon in the gutter in XCode.

## 📄 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/storyblok/storyblok-swift?tab=contributing-ov-file) for details on:
- Code style and standards
- Pull request process
- Development workflow
- Testing requirements

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [Storyblok Documentation](https://www.storyblok.com/docs)
- [Storyblok Website](https://www.storyblok.com)
- [Storyblok Status](https://status.storyblok.com)
- [Storyblok GitHub Organization](https://github.com/storyblok)
