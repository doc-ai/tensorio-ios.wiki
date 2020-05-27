## Introduction

Tensor/IO is declarative, On-Device Machine Learning for iOS, Android, and React Native, with support for packaging models, deploying them, prediction, training, and federated learning.

## TensorFlow Compatibility

If you are using the TensorFlow backend with Tensor/IO and require a specific build of TensorFlow, use this table to lock Tensor/IO to a version that targets the desired build of TensorFlow.

<table>
<tr><th>Tensor/IO</th><th>TensorFlow</th></tr>
<tr><td>v1.0</td><td>v1.13</td></tr>
<tr><td>v1.1</td><td>v1.15</td></tr>
</table>

For example, in your Podfile the following to lock yourself to the TF 1.13 backend:

```rb
pod 'TensorIO', '~> 1.0.0'
```

That version specifier ensures you will update to the latest 1.0.x builds but never 1.1.

To lock yourself to the 1.15 backend, use:

```rb
pod 'TensorIO', '~> 1.1.0'
```

And so on.

Patch updates with a major.minor release will continue to target that version of TensorFlow. A release that targets TensorFlow 2.0 is in progress and is hopefully forthcoming.

## Roadmap

Also refer to our [Project Roadmap](https://github.com/doc-ai/tensorio-ios/wiki/Roadmap). Additional documentation is forthcoming.

## Submit to Cocoapods

Ensure you have updated the `s.version` in the *TensorIO.podspec* and have tagged a release matching that version on master. Then run:

```
$ pod lib lint --skip-import-validation --allow-warnings
$ pod trunk push TensorIO.podspec --skip-import-validation --allow-warnings
```

For more information see [Releasing an Update](https://github.com/doc-ai/tensorio-ios/wiki/Releasing-an-Update).

~

Last Updated 5/12/27