## Configuration Parameters

The `.yml` files contain several mandatory parameters, and these **cannot** be renamed, or removed from the configuration. These parameters are listed below:

| Parameter | Explanation |
| --------- | ----------- |
| architecture | "dense" for fully-connected NNs, "conv" for convolutional NNs |

| train_size | The % of full data to be used for training. Must be included under "training_parameters" |
| shuffle    | Whether to shuffle the data (recommended to be `true`). Must be included in "training_parameters" |
| features | List of features to use in training |
| arch_parameters | Architecture parameters to use for the model|
| n_classes Number of output labels from the NN. Must be included "arch_parameters"|
| lambda_lip| lipschitz constant to use for constrained model. Must be included "arch_parameters"|
| n_nodes| list of the hidden layers. Must be included "arch_parameters"|
