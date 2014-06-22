A third version of tnnlib, with updated interface. Improved calculation time. Better interface much more flexible, perceptron can be defined as:

```    
    typedef nn::Perceptron<float, 
                           nn::NeuralLayer<nn::Neuron, nn::SigmoidFunction, float, 2>, 
                           nn::NeuralLayer<nn::Neuron, nn::TanhFunction, float, 20>, 
                           nn::NeuralLayer<nn::Neuron, nn::SigmoidFunction, float, 1>
                         > Perceptron;
```

Where the input layer has 2 neurons, and is using Sigmoid activation function. The second hidden layer has 20 neurons. Finally the output layer has 1 neuron (1 output).