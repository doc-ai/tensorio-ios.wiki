## Packaging Models with an Application

Models may be packaged directly with an application and loaded from the filesystem.

## Model Identifiers

A model is uniquely identified by a triple of information: (model id, hyperparameters id, checkpoint id).

## Deploying and Updating Models with TensorIO Models

[Tensor/IO Models](https://github.com/doc-ai/tensorio-models) is our server application for the live deployment of models to device. Tensor/IO includes a corresponding client in its Deploy module that can list, retrieve, and update models from deployment infrastructure.

Install the `Deploy` module with Tensor/IO by adding it to your pod file, and run pod install:

```ruby
target 'App' do
  pod 'TensorIO'
  pod 'TensorIO/Deploy'
end
```

All direct interaction with the Tensor/IO Models server API takes place through an instance of `TIOModelRepositoryClient`. If you want to retrieve a list of models available from your server infrastructure, 

Last updated 7/8/19.