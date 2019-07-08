## Packaging Models with an Application

Models may be packaged directly with an application and loaded from the filesystem.

## Deploying and Updating Models with TensorIO Models

[Tensor/IO Models](https://github.com/doc-ai/tensorio-models) is our server application for the live deployment of models to device. In the `Deploy` module, Tensor/IO includes a corresponding client that can list, retrieve, and update models from deployment infrastructure.

Install the `Deploy` module with Tensor/IO by adding it to your pod file:

```ruby
target 'App' do
  pod 'TensorIO'
  pod 'TensorIO/Deploy'
end
```

Last updated 7/8/19.