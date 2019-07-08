## Packaging Models with an Application

Models may be packaged directly with an application and loaded from the filesystem. This will often be a first step before you deploy updates to those models from server infrastructure. For more information on packing models with an application, see [Packaging Models](https://github.com/doc-ai/tensorio-ios/wiki/Packaging-Models).

## Model Identifiers

A model is uniquely identified by a triple of information: (model id, hyperparameters id, checkpoint id).

## Deploying and Updating Models with Tensor/IO Models

[Tensor/IO Models](https://github.com/doc-ai/tensorio-models) is our server application which supports the live deployment of models to device. Tensor/IO includes a corresponding client in its Deploy module that can list, retrieve, and update models from deployment infrastructure.

Install the `Deploy` module with Tensor/IO by adding it to your pod file, and run pod install:

```ruby
target 'App' do
  pod 'TensorIO'
  pod 'TensorIO/Deploy'
end
```

All direct interaction with the Tensor/IO Models server API takes place through an instance of `TIOModelRepositoryClient`. If you want to retrieve a list of models available from your server infrastructure or dynamically install new models, you will need to use this class. 

If, however, you are only interested in keeping pre-packaged models updated, you can use the `TIOModelUpdater` utility class, whose sole purpose is to check for model updates, download, and install them. It is injected with an instance of `TIOModelRepositoryClient` when it is initialized, so you will still require some familiarity with that class.

### TIOModelRepositoryClient

A repository client will typically require a custom URL Session, so the first step towards setting up a client is the creation of a custom URL Session and configuration. The Tensor/IO Models server requires an authorization token, so you'll add that to your custom configuration:

```objc
NSURLSessionConfiguration *configuration = NSURLSessionConfiguration.defaultSessionConfiguration;
    
configuration.HTTPAdditionalHeaders = @{
  @"Authorization": @"YourAuthToken"
};
    
NSURLSession *URLSession = [NSURLSession sessionWithConfiguration:configuration];
```

The client uses a separate URL Session for file downloads which does not require an authorization token, and if you are not supporting background sessions, you can leave this value empty.

Finally, you'll need the URL of your Tensor/IO Models server:

```objc
NSURL *baseURL = [NSURL URLWithString:@"https://myserver.com/path/v1"];
```

With a URL Session configured and the server URL in hand, you are ready to set up the client:

```objc
TIOModelRepositoryClient *client = [[TIOModelRepositoryClient alloc] initWithBaseURL:baseURL session:URLSession downloadSession:nil];
```

### Using the Client

The repository client implements all the primitive GET and download methods you need to interact with the server. Each method is executed asynchronously off the main thread and takes a callback which returns the parsed results or an error, also executed off the main thread.

For example, to execute a health check against the server:

```objc
[client GETHealthStatus:^(TIOMRStatus * _Nullable response, NSError * _Nullable error) {
  if (error) {
    // handle error
    return;
  }
        
  NSLog(@"%@", status);
}];
```

Refer to the `TIOModelRepositoryClient` header files for a list of available methods and for more information about them.

### Background Sessions

...

### TIOModelUpdater

...

Last updated 7/8/19.