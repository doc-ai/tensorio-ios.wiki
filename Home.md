## Introduction

Tensor/IO is declarative, On-Device Machine Learning for iOS, Android, and React Native, with support for packaging models, deploying them, prediction, training, and federated learning.

## Roadmap

Also refer to our [Project Roadmap](https://github.com/doc-ai/tensorio-ios/wiki/Roadmap). Additional documentation is forthcoming.

## Submit to Cocoapods

Ensure you have updated the `s.version` in the *TensorIO.podspec* and have tagged a release matching that version on master. Then run:

```
$ pod lib lint --skip-import-validation --allow-warnings
$ pod trunk push TensorIO.podspec --skip-import-validation --allow-warnings
```

~

Last Updated 5/12/20