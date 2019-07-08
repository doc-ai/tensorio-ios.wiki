## Packaging Models with an Application

Models may be packaged directly with an application and loaded from the filesystem. This will often be a first step before you deploy updates to those models from server infrastructure. For more information on packing models with an application, see [Packaging Models](https://github.com/doc-ai/tensorio-ios/wiki/Packaging-Models).

## Model Identifiers

A model stored on a Tensor/IO Models server is uniquely identified by a triple of information: (model id, hyperparameters id, checkpoint id). These are arbitrary strings that you can set in any way you like.

From the client's side, the Model Bundle and Model classes share a single string identifier that is taken from a model bundle's model.json file. Models that you intend to package and deploy with a Tensor/IO models server must provide that triple of information in the following format:

```
tio:///models/{model-id}/hyperparameters/{hyperparameters-id}/checkpoints/{checkpoint-id}
```

So that this field in the model.json file might look like:

```json
{
  "id": "tio:///models/{model-id}/hyperparameters/{hyperparameters-id}/checkpoints/{checkpoint-id}",
}
```

Note that this format is simply a URL with the "tio" scheme and no server, and it corresponds directly to the path of the model on a Tensor/IO server.

A model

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

Model downloads will often require some time. If the user backgrounds your application while a download is taking place, the OS may pause or terminate the download. For this reason you will typically want to configure support for background activity on the download URL Session. In the previous example we passed nil to the client for the download session. Here we will configure one with support for background activity.

There are two steps to support background file downloads on a repository client. The first requires you to configure a custom URL Configuration with a unique identifier and to prepare a URL Session Delegate that knows how to respond to background session callbacks. Both these items must be passed to your custom URL Session. We provide utility classes to help here.

The second step requires responding to background URL Session events on the application delegate, which involves the unique identifier used with the URL Configuration.

First set up the custom download session:

```objc
NSURLSessionConfiguration *backgroundConfiguration = [NSURLSessionConfiguration backgroundSessionConfigurationWithIdentifier:TIOModelRepositoryClient.backgroundSessionIdentifier];
TIOMRClientSessionDelegate *delegate = [[TIOMRClientSessionDelegate alloc] init];
NSURLSession *downloadSession = [NSURLSession sessionWithConfiguration:backgroundConfiguration delegate:delegate delegateQueue:nil];
```

And initialize your client with it:

```objc
TIOModelRepositoryClient *client = [[TIOModelRepositoryClient alloc] initWithBaseURL:baseURL session:URLSession downloadSession:downloadSession];
```

Notice that we create a background session configuration with an identifier provided by `TIOModelRepositoryClient`, create an instance of a `TIOMRClientSessionDelegate` session delegate, a helper utility which acts as a proxy and forwards delegate callbacks to the repository client, and then instantiate a URL Session with these two objects.

In the second step you must handle background URL Session events from your application delegate. Add the following method and code to your application delegate class:

```objc
- (void)application:(UIApplication *)application handleEventsForBackgroundURLSession:(nonnull NSString *)identifier completionHandler:(nonnull void (^)(void))completionHandler {
  if ([identifier isEqualToString:TIOModelRepositoryClient.backgroundSessionIdentifier]) {
    TIOMRClientBackgroundSessionHandler.sharedInstance.handler = completionHandler;
  }
}
```

Here, the OS is providing a completion handler for a background URL Session that must be called when a background task is completed. Because an application may have more than one background session, a unique identifier is used to associate a handler with a session. We receive the unique identifier and completion handler from the OS, check that the identifier matches the one we configured our URL Session with, and send that completion handler to a utility class which holds onto it and makes it available to the repository client, which calls it when it has completed a download task.

Now, if you go to download or update a model in the simulator and send the application to the background while the download is taking place, you will see the download pause briefly and then continue after the OS has moved the task into the background.

### TIOModelUpdater

Using a `TIOModelRepositoryClient` directly can be tedious, as you will often need to make multiple asynchronous calls to accomplish a given task. If you only need to update models that are pre-packaged with an application then you can use the `TIOModelUpdater` class. With a single method, this class encapsulates the multiple API calls needed to update a model, downloads a model bundle, validates it, and updates the existing model on the filesystem in place.

A `TIOModelUpdater` takes a `TIOModelRepositoryClient` and a model bundle on initialization. Use the client you previously initialized, and use an instance of `TIOModelBundle` that points to a model bundle on the filesystem:

```objc
TIOModelRepositoryClient *client = [[TIOModelRepositoryClient alloc] initWithBaseURL:baseURL session:URLSession downloadSession:downloadSession];
TIOModelBundle *bundle = [[TIOModelBundle alloc] initWithPath:@"/path/to/modelbundle"];
TIOModelUpdater *updater = [[TIOModelUpdater alloc] initWithModelBundle:bundle repository:client];
```

Begin updating a model with a single method call, which will check for an update, download it, validate it, and update the model in place:

```objc
[updater updateWithValidator:nil callback:^(BOOL updated, NSURL * _Nullable updatedBundleURL, NSError * _Nullable error) {
  if (error != nil) {
    // handle error
    return;
  }

  if (!updated) {
    // nothing to do
    return;
  }
  
  // Reload the model from the updated URL if you are using it     
}];
```

If you are actively using the model you should immediately reload it once the update is complete.

~

Last updated 7/8/19.