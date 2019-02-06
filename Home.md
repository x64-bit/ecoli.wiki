**Anjo P.'s science fair project for 2019. Copyright. Do not steal.** I can't really do anything about it if you do, but don't. I don't even have copyright over this.

***
# What is this?

This project attempts to train an LSTM to predict E. coli case counts on a weekly basis. My end goal for this project is to be a full-fledged program that institutions like the CDC can use to dynamically help fight food poisoning and other infections in real-time.

# What's an LSTM?

An LSTM is a specific type of neural network. Neural networks are machine learning algorithms modeled after the brain.

Like a brain, a neural network has neurons, which hold an activation value. (Think of this as whether a neuron in your brain has fired or not.) These neurons share connections with each other, which send signals to the neurons they connect to with varying strengths. By tweaking these strengths, we can make the neurons fire in a specific way.

This means that if you have a layer of neurons acting as the input - senses, if you will - a couple of neuron layers for number crunching, usually called hidden layers, and an output layer, you can feed a specific input and tweak the connections to make the output fire in whatever way you want. We can feed pictures of dogs to a neural network, tweak the strengths and biases, and have it tell us what it's looking at!

The issue with this format of input-hidden-output neural networks, called feed-forward neural networks, is that they can't predict time series. If you were to give it the history of a stock, its predictions wouldn't be very flexible.

Recurrent Neural Networks get around that by feeding the network's output back into the input. An LSTM is a powerful form of Recurrent Neural Network that learns specifically what signals to forget and what to remember. This makes it powerful at predicting time series, such as stocks, reading texts, or my project - how many people will soil their jeans from E. coli.

# Why this project?

I live in Salinas, CA - the literal Salad Bowl of the world. If a batch of lettuce gets tainted, we're the prime suspect. I figured it would be an interesting topic to tackle with deep learning - very little LSTM research regarding epidemics is being done, much less food poisoning.