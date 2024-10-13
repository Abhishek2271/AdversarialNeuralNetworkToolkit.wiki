##This wiki describes steps to use the tool as an application.

The API has three main modules:
1. train_net.py
2. attack_net.py (_/CreateAttacks/attack_net.py_)
3. inference_net.py (_/Inference/inference_net.py_)

These three modules can be used to train, attack, and perform inferences. A use case is already developed and well commented, and thus can be used as a reference.

The steps below are for performing single inference/ attack transfer using the [_config.yml_](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/blob/master/ANNT/config.yaml) file and the corresponding [_run_exp.py_](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/blob/master/ANNT/run_exp.py) parser;   _config_transfer_attack_multi_runs.yaml_ and the respective parser _run_transfer_attacks_multi_runs.py_ can be used to perform transfers on multiple target models at once.  
Please also refer to the [_config.yml_](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/blob/master/ANNT/config.yaml), the comments show what parameters are required to start a task

## For training:
#### a. By using the config.yml file:
1. Update the "task" --> "type" to "training".  
Then in the "training-options" section:  
2. Specify the dataset that the model is to be trained on in the "dataset" field.
   For now, mnist and cifar10 are supported
3. Specify the model architecture to be trained in the "model" field.   
   This can be lenet5, resnet_3(Resnet20), resnet_5(Resnet32), resnet_7 (ResNet44)).
   Please see [config.yaml](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/blob/master/ANNT/config.yaml) for more details 
4. Specify the quantization bitwidth in the "precision" field.
   Specify as (1,1,32) 1-bit weight, 1-bit activation, 32-bit gradient
5. To initiate the training run "run_exp.py" file.


## For creating adversarial examples:
In the config.yml file:
1. Update the "task" --> "type" to "attack"  
Then in the "attack-options" section:  
2. Set the "attack-mode" to "create".  
In the "create-attack" section:  
3. Load a saved model on which the attack is to be created in the "load-model" field. This can be a Tensorflow checkpoint. For Example, [in this repo](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/tree/master/logs/train_log/cifar_a-cifar10-FP/min-val_cross_entropy_loss).   
4. Specify the base-model, that is the type of the model to load in the "base-model" field.
   This can be lenet5, resnet_3(Resnet20), resnet_5(Resnet32), resnet_7 (ResNet44)).
5. Specify the attack algorithm to use in the "algorithm" field.
   Currently, fgsm, jsma, UAP, cw attack, and the boundary attack are supported.
6. Specify the dataset to created the adversarial examples in the "dataset" field. Data points will be sampled from this dataset.
7. Specify the quantization bitwidth of the loaded model in the "precision" field.
8. To initate the attack creation run "run_exp.py" file.

## For adversarial transfer:
In the config.yml file:
1. Update the "task" --> "type" to "attack"  
Then in the "attack-options" section:  
2. Set the "attack-mode" to "transfer".  
In the "transfer-attack" section:  
Specify source properties in the "Source" section:  
3. Add the location of the .npz file containing adversarial examples in the "source-images" field. For example, [in this repo](https://github.com/Abhishek2271/AdversarialNeuralNetworkToolkit/blob/master/logs/trained_images/cifar10-FP/mnist_conv_adv_pre-FP--run-0)
4. Specify the dataset used to create the adversarial examples in the "dataset" field.
Specify target properties in the "Target" section:  
7. Load a saved model on which the attack is to be transferred (target model) in the "target-model" field. This can be a Tensorflow checkpoint.
8. Specify the base-model, that is the type of the target mode "base-model" field.
9. Specify the quantization bitwidth of the loaded model in the "precision" field.
10. To initate the attack creation run "run_exp.py" file.

