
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
M1:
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

M3:

Strong Prompt
- Goal what you want and why
- Context, relevent information, files, what already exists
- Constraints, language, libraries, style and what not to touch
- Definition of done, tests pass, specific output, file created
- Process, how the ai should proceed, ask questions while or build and ask

Habits
- Ask for a plan and approve before code
- One feature at a time
- Have the ai test itself
- Have the AI explain the code
- After long convo, summarize and restart the chat

- Memory files are a markdown file the agent reads at the start of a session
- They contain short instructions, commands, rules, and lessons for the agent to recontextualize itself with

Session routine
- Session start prompt, context, rules, and criteria

Session end prompt

Before we stop: 
1) Summarize what we built and what's still open. 
2) List anything I should understand better, with a 2-sentence explanation 
each. 
3) Propose additions to CLAUDE.md "Lessons learned" (only things that will 
matter next time). 
4) Draft a commit message. 
5) Is anything we did today 
something I'll repeat? If so, suggest turning it into a skill.

Skills

- similar multi step instructions can be made into a skill
- /skillname to run
- skills can hold large amount of procedures since they are only used when called

Claude Plugins

- find skills that have already been made by others so you don't have too

Three useful plugins
- Atlassian for jira
- Claude engineering
- Claude skill creator
