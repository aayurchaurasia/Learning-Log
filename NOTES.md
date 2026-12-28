
# AI Engineering Learning Log

# Session 1 - Developer Environment Setup

## What I Installed
- VS Code
- Python
- Git
- Node.js
- Claude Code
- Ollama

## What I Learned
- How to use PowerShell.
- How to install developer tools.
- How to verify installations.
- How to use Git and GitHub.

## Problems Encountered
- Gemini CLI deprecated and google account age not verified

## How I Solved Them
- 

## Next Steps
- M1 and M3

## Session 2 - M1 and M3 moduals
- In AI computer finds the rules

TRAINING LOOP
- Predict by feeding an example and getting the model's guess
- Measure the error using a loss function, lower is better
- Use the gradient to turn the knobs to reduce the error. Best done with backpropagation
- Each step is gradient decent, the size of each step is the learning rate

- Training is learning the knobs, slow expensive, done occasionally, needs lots of data and GPU
- Inference using the trained model to make predictions, fast, cheap, used for chatting

- Inference is run on small devices. Called edge AI where hardware and AI meet.

Training data sets
- Training set (70-80%), model learns from this
- Validation set (10-15%), check progress and tuning
- Test set (10-15%), Used once at the end, honest score.

- Overfitting is when the model memorized the training data, including its noise. Good training score bad test score
- underfitting is when the model is too simple to capture the pattern, bad on both scores.

Types of ML
- Supervised, labeled examples
- Unsupervised, unlabeled examples
- Reinforcement, reward from trial and error
- Self-supervised, predicts hidden parts of its own data

Gradient Descent analogy

Think of gradient descent as a tracking (counter-type) ADC: a feedback loop that nudges a stored digital value until its output matches a target.

The circuit

A tracking ADC finds the digital code for an unknown analog voltage:

A register holds the current guess.
A DAC converts that guess to a voltage.
A comparator compares it with the input and outputs "too high" or "too low."
An up/down counter adjusts the register by one step on the next clock edge.

The circuit never solves for the answer directly. It measures which way it's wrong, takes a step, and repeats.
