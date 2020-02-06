The following has been tested with TensorFlow 1.13, 1.14, and 1.15 using the Estimator APIs.

# Inference

The TensorFlow backend supports both inference and training. Preparing models for inference is straightforward.

### Prep

Activate your tensorflow virtual environment or make sure you have the tensorflow package installed, and at the command line confirm that the saved_model_cli is available:

```
$ which saved_model_cli
/path/to/tensorflow/bin/saved_model_cli
```

### Export

Export your model to the saved_model format using any of a number of the built in tensorflow APIs, as you normally would to package your model for inference. We use the estimator API with a serving input receiver function:

```python
def save_model(model_dir, output_dir, dims):
  estimator = tf.estimator.Estimator(
    model_fn=model_fn, 
    model_dir=model_dir)
  estimator.export_saved_model(
    output_dir, 
    lambda:serving_input_receiver_fn(),
    as_text=False)
```

This should produce a directory with the following structure, which is effectively the inference graph with a checkpoint:

```
exported_model/
  saved_model.pb
  variables/
    variables.data-00000-of-00001
    variables.index
```

### Saved Model CLI

Get information about your model's input and output layers using tensorflow's saved model cli. We need the name and the shape of our input and output nodes for Tensor/IO's model.json file:

```
$ saved_model_cli show --all --dir exported_model

MetaGraphDef with tag-set: 'serve' contains the following SignatureDefs:

signature_def['serving_default']:
  The given SavedModel SignatureDef contains the following input(s):
    inputs['image'] tensor_info:
        dtype: DT_FLOAT
        shape: (-1, 128, 128, 3)
        name: image:0
  The given SavedModel SignatureDef contains the following output(s):
    outputs['class'] tensor_info:
        dtype: DT_INT32
        shape: (-1, 1)
        name: ToInt32_1:0
    outputs['probability'] tensor_info:
        dtype: DT_FLOAT
        shape: (-1, 1)
        name: sigmoid:0
```

In this case I have an input layer named `image` (the trailing ':0' can be disregarded unless you have more than one layer with this name), and two output layers. The output layer I'm interested in is `sigmoid`. Including the batch dimension, which is relevant to Tensor/IO's TensorFlow backend, the shapes are `[-1,128,128,3]` and `[-1,1]`, respectively.

### Model.json

We'll use this information about layer names and shapes to prepare our model.json file. The relevant fields are found in the `"inputs"` and `"outputs"` keys. Note that the input corresponds to the image layer in our model along with its shape and that the output corresponds to the sigmoid layer and its shape. We specify the RGB format and pixel normalization in `[0,1]` because that is how this model has been set up. Your values may be different.

```json
{
  "name": "Image Prediction Model",
  "details": "Based on MobileNetV2 architecture",
  "id": "whatever-you-want",
  "version": "1",
  "author": "doc.ai",
  "license": "Apache License. Version 2.0 http://www.apache.org/licenses/LICENSE-2.0",
  "model": {
    "file": "exported_model",
    "quantized": false,
    "type": "image.classification.example",
    "backend": "tensorflow",
    "modes": ["predict"]
  },
  "inputs": [
    {
      "name": "image",
      "type": "image",
      "shape": [-1,128,128,3],
      "format": "RGB",
      "normalize": {
        "standard": "[0,1]"
      }
    }
  ],
  "outputs": [
    {
      "name": "sigmoid",
      "type": "array",
      "shape": [-1,1]
    }
  ]
}

```

### Packaging the Model

First note in the model.json file that the `"model.file"` field must be the name of the folder that contains the saved_model export. I typically use "predict" here but we named our folder "exported_model" in the above example, so'll we continue to use that.

With you model.json ready and your exported_model folder in hand, you are now ready to package this model for use with Tensor/IO. Simply create a new directory with the .tiobundle extension and place the model.json and exported_model folder in it. The directory structure will look like:

```
my_model.tiobundle/
  model.json
  exported_model/
    saved_model.pb
    variables/
      variables.data-00000-of-00001
      variables.index
```

Add that tiobundle to your project. You may now load and use that model from your app.

For more information about packaging models for deployment, see [Packaging-Models](https://github.com/doc-ai/tensorio-ios/wiki/Packaging-Models)

# Training

Preparing models for training on device with the TensorFlow backend requires a little more preparation. You will need to make a number of changes to your `model_fn` and then you will have to export the model for training using an experimental mode. 

Last updated 2/5/20.