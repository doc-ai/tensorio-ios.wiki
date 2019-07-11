Information about federated learning with [TensorIO Flea](https://github.com/doc-ai/tensorio-models) is forthcoming.

### Placeholders

You may want to inject placeholder values into a model in addition to the training features and labels. With the Estimator API you can add placeholders using `tf.placeholder_with_default` and take values from the model_fn's params parameter.

Here we are just setting up a placeholder with a default value for the adam optimizer's training rate, which we can then change with a task placeholder.

First add placeholder in python. Note you must use a vector and reshape to scalar until https://github.com/doc-ai/tensorio-ios/issues/32 is resolved.

```python
# placeholders: must not be scalars until tensor/io issued #32 is resolved, so reshape

adam_learning_rate = tf.placeholder_with_default([1e-4], shape=(1), name="placeholder_adam_learning_rate")
adam_learning_rate = tf.reshape(adam_learning_rate, ())

optimizer = tf.train.AdamOptimizer(learning_rate=adam_learning_rate)
```

Export for training as usual and in the model.json file note the placeholder:

```json
{
  "placeholders": [
    {
      "name": "placeholder_adam_learning_rate",
      "type": "array",
      "dtype": "float32",
      "shape": [1]
    }
  ]
}
```

Finally, set the placeholder value in task.json:

```json
{
  "taskParameters": {
  "numEpochs": 10,
  "batchSize": 2,
  "shuffle": false,
  "placeholders": [
    {
      "name": "placeholder_adam_learning_rate",
      "type": "array",
      "dtype": "float32",
      "shape": [1],
      "value": [0.001]
    }
  ]
}
```

Note that the description of the placeholder in task.json **must** match the description of the placeholder in model.json, except for the addition of the *value* field, otherwise training will fail and raise an error.

~

Last updated 7/11/19.