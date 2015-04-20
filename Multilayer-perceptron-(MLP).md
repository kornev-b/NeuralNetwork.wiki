A multilayer perceptron (MLP) is a feedforward artificial neural network model that maps sets of input data onto a set of appropriate outputs. A MLP consists of multiple layers of nodes in a directed graph, with each layer fully connected to the next one. Except for the input nodes, each node is a neuron (or processing element) with a nonlinear activation function. MLP utilizes a supervised learning technique called backpropagation for training the network. MLP is a modification of the standard linear perceptron and can distinguish data that are not linearly separable.

### Simple model of MLP
![A simplified model of MLP](http://www.intechopen.com/source/html/39071/media/f2.jpg)

### Application of MLPs
MLPs have been applied to a very wide range of problems...  

![Application of MLPs](https://github.com/kornev-b/NeuralNetwork/blob/master/img/mlp_applications.png)  

Examples:   
Patients’ lengths of stay.  
Stock price forecasting.  
Image recognition.  
Car driving control.  
...  

## Theory
### Activation function
If a multilayer perceptron has a linear activation function in all neurons, that is, a linear function that maps the weighted inputs to the output of each neuron, then it is easily proved with linear algebra that any number of layers can be reduced to the standard two-layer input-output model (see perceptron). What makes a multilayer perceptron different is that some neurons use a nonlinear activation function which was developed to model the frequency of action potentials, or firing, of biological neurons in the brain. This function is modeled in several ways.

The two main activation functions used in current applications are both sigmoids, and are described by  

![Two mainly used activation functions](https://github.com/kornev-b/NeuralNetwork/blob/master/img/activation_functions_formula.png) 

in which the former function is a hyperbolic tangent which ranges from -1 to 1, and the latter, the logistic function, is similar in shape but ranges from 0 to 1. Here y{i} is the output of the i-th node (neuron) and v{i} is the weighted sum of the input synapses. Alternative activation functions have been proposed, including the rectifier and softplus functions. More specialized activation functions include radial basis functions which are used in another class of supervised neural network models.

### Layers
The multilayer perceptron consists of three or more layers (an input and an output layer with one or more hidden layers) of nonlinearly-activating nodes and is thus considered a deep neural network. Each node in one layer connects with a certain weight w{ij} to every node in the following layer. Some people do not include the input layer when counting the number of layers and there is disagreement about whether w{ij} should be interpreted as the weight from i to j or the other way around.

## Learning  

### General idea
1 Send the MLP an input pattern, x, from the training set.  
2 Get the output from the MLP, y.  
3 Compare y with the “right answer”, or target t, to get the error quantity.  
4 Use the error quantity to modify the weights, so next time y will be closer to t.  
5 Repeat with another x from the training set.

### Learning and Error Minimization
Try to minimise the difference between the actual and desired outputs:  

![Difference between desired and actual output](https://github.com/kornev-b/NeuralNetwork/blob/master/img/diff_between_desired_and_actual_output_formula.png)  

We define an error function to represent such a difference over a set of inputs.

Typical error function: mean squared error (MSE)

For example, the mean squared error can be defined as:  
![Mean squared function](https://github.com/kornev-b/NeuralNetwork/blob/master/img/msf_formula.png)  

where  
N is the number of patterns,  
t{p} is the target output for the pattern p,  
o{p} is the output obtained for the pattern p, and  
The 2 makes little difference, but is inserted to make life easier later on!

This tells us how “good” the neural network is.
Learning aims to minimize the error E(W) by adjusting the weights W .

### Gradient Descent
One technique that can be used for minimizing functions i gradient descent.
Can we use this on our error function E?

We would like a learning rule that tells us how to update weights, like this:  

![Learning rule](https://github.com/kornev-b/NeuralNetwork/blob/master/img/learning_rule_weigths_update_formula.png) 

But what should ∆w{ij} be?

### Gradient and Derivatives: The idea
![Derivative](https://github.com/kornev-b/NeuralNetwork/blob/master/img/derivative.png)  
The derivative is a measure of the rate of change of a function, as its input changes.  
Consider a function y = f(x).  
The derivative dy/dx indicates how much y changes in response to changes in x.  
If x and y are real numbers, and if the graph of y is plotted against x, the derivative measures the slope or gradient of the line at each point, i.e., it describes the steepness or incline.

![Gradient descent. Direction to go.](https://github.com/kornev-b/NeuralNetwork/blob/master/img/gradient%20descent.png)

dy/dx > 0 implies that y increases as x increases.  
**If we want to find the minimum y, we should reduce x.**  
dy/dx < 0 implies that y decreases as x increases.  
**If we want to find the minimum y, we should increase x.**  
dy/dx = 0 implies that we are at a minimum or maximum or a plateau.  

To get closer to the minimum:  
![Gradient descent](https://github.com/kornev-b/NeuralNetwork/blob/master/img/gd_formula.png)  

where η indicates how much we would like to reduce or increase x and dy/dx tells us the correct direction to go.

OK... so we know how to use derivatives to adjust one input value.  
But we have several weights to adjust!  
We need to use partial derivatives.  
A partial derivative of a function of several variables is its derivative with respect to one of those variables, with the others held constant.  
In our learning rule case, if we can work out the partial derivatives, we can use this rule to update the weights:  
![Learning rule of weights update](https://github.com/kornev-b/NeuralNetwork/blob/master/img/learning_rule_weigths_update_formula.png) 

where  
![Delta definition](https://github.com/kornev-b/NeuralNetwork/blob/master/img/delta_formula.png) 

∆w{ij} tells us in which direction and how much we should change each weight to roll down the slope (descend the gradient) of the error function E.  
So, how do we calculate ∂E / ∂w{ij}? 

### Using Gradient Descent to Minimize the Error  
Recall the mean squared error function E, which we want to minimize:  
![Mean squared function](https://github.com/kornev-b/NeuralNetwork/blob/master/img/msf_formula.png)  
If we use a sigmoid activation function f , then the output of neuron i for pattern p is  
![Output of neuron with sigmoid activation function](https://github.com/kornev-b/NeuralNetwork/blob/master/img/neuron_output_sigmoid_function_formula.png)  
where a is a pre-defined constant.
And u{i} is the result of the input function in neuron i:  
![Weighted sum of inputs](https://github.com/kornev-b/NeuralNetwork/blob/master/img/weighted_sum.png)  
For the p-th pattern and the i-th neuron, we use gradient descent on the error function:  
![Gradient of error function](https://github.com/kornev-b/NeuralNetwork/blob/master/img/delta_after_gradient_descent_on_error_function_formula.png)  
where f'(u{i}) = df /du{i} is the derivative of f with respect to ui.  
If f is the sigmoid function,  
![Derivative of sigmoid function](https://github.com/kornev-b/NeuralNetwork/blob/master/img/sigmoid_derivative_formula.png)  

![Neurons interaction](https://github.com/kornev-b/NeuralNetwork/blob/master/img/neurons_interaction.png)  
So, we can update weights after processing each pattern, using this rule:  
![Delta update rule for each input pattern](https://github.com/kornev-b/NeuralNetwork/blob/master/img/delta_update_rule_for_each_pattern.png)  
This is known as the generalized delta rule.  
Note that we need to use the derivative of the activation function f.  
So, f must be differentiable!  
The threshold activation function is not continuous, thus not differentiable!  
The sigmoid activation function has a derivative which is “easy” to calculate.  

### Updating Output vs Hidden Neurons  
![Interaction of neurons in several layers](https://github.com/kornev-b/NeuralNetwork/blob/master/img/three_layers_neurons_interaction.png)  
![Output neurons update rule](https://github.com/kornev-b/NeuralNetwork/blob/master/img/output_neurons_update_rule.png)  
This δp{i} is only good for the output neurons, since it relies on target outputs.  
But we don’t have target output for the hidden nodes! What can we use instead?  
![Hidden neurons update rule](https://github.com/kornev-b/NeuralNetwork/blob/master/img/delta_hidden_neurons.png)  
This rule propagates error back from output nodes to hidden nodes.  
If effect, it blames hidden nodes according to how much influence they had.  
So, now we have rules for updating both output and hidden neurons!  

## Backpropagation  
Backpropagation updates an MLP’s weights based on gradient descent of the error function.  

### Online/Stochastic Backpropagation  
1: Initialize all weights to small random values.  
2: repeat  
3:    for each training example do  
4:       Forward propagate the input features of the example to determine the MLP’s outputs.  
5:       Back propagate the error to generate ∆w{ij} for all weights w{ij}.  
6:       Update the weights using ∆w{ij}.  
7:    end for  
8: until stopping criteria reached.

### Batch Backpropagation  
1: Initialize all weights to small random values.  
2: repeat  
3: for each training example do  
4: Forward propagate the input features of the example to determine the MLP’s outputs.  
5: Back propagate the error to generate ∆w{ij} for all weights w{ij}.  
6: end for  
7: Update the weights based on the accumulated values ∆w{ij}.  
8: until stopping criteria reached.  

