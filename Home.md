## Introduction

Tensor/IO is declarative, On-Device Machine Learning for iOS, Android, and React Native, with support for packaging models, deploying them, prediction, training, and federated learning.

## TensorFlow Compatibility

If you are using the TensorFlow backend with Tensor/IO and require a specific build of TensorFlow, use this table to lock Tensor/IO to a version that targets the desired build of TensorFlow.

<table>
<tr><th>Tensor/IO</th><th>TensorFlow Build</th><th>Compatible with Models Built in TF</th></tr>
<tr><td>v1.0</td><td>v1.13</td><td>v1.13 - v1.15</td></tr>
<tr><td>v1.1</td><td>v1.15</td><td>v1.13 - v2.0</td></tr>
<tr><td>v1.2</td><td>v2.0</td><td>v1.13 - v2.2</td></tr>
</table>

For example, use the following in your Podfile to lock yourself to the TF 1.13 backend:

```rb
pod 'TensorIO', '~> 1.0.0'
```

That version specifier ensures you will update to the latest Tensor/IO 1.0.x builds, which use TF 1.13, but never to Tensor/IO 1.1 builds, which use TF 1.15.

To lock yourself to the 1.15 backend, use:

```rb
pod 'TensorIO', '~> 1.1.0'
```

And so on.

Patch updates with a major.minor release will continue to target that version of TensorFlow. 

Our v2.0 on-device build of TensorFlow will be the last major.minor update to it, as all support for building the full version of TensorFlow for iOS has been removed from TF v2.1 on.

## Roadmap

See [Project Roadmap](https://github.com/doc-ai/tensorio-ios/wiki/Roadmap).

## Submitting an Update

See [Releasing an Update](https://github.com/doc-ai/tensorio-ios/wiki/Releasing-an-Update).

~

Last Updated 6/5/27