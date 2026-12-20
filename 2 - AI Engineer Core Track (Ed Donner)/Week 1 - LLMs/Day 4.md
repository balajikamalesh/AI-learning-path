# Transformers
- 2017, Google scientists publish seminal paper "Attention is all you need" proposing a new model architecture called the "Transformer"
- A Transformer is a neural network architecture used in modern LLMs (GPT, Gemini, Claude, Llama) to understand context and relationships between tokens.
- How LLMs generate text
 - Predict the next token based on previous tokens.
 - Add the predicted token to the sequence.
 - Repeat until the response is complete.
- Transformers use self-attention to understand relationships between tokens and neural network layers to process that information, enabling LLMs to generate contextually relevant text.

## How it works
- **Tokenization**: Splits input text into smaller units (tokens) and converts them into numerical IDs.
- **Embeddings**: Converts token IDs into numerical vectors representing their meaning.
- **Positional Encoding**: Adds information about the position/order of tokens.
- **Self-Attention**: Determines how much each token should pay attention to other tokens to understand context.
- **Multi-Head Attention**: Uses multiple attention heads to learn different types of relationships simultaneously.
- **Feed-Forward Network**: Further processes and transforms the information.
- **Output Layer**: Predicts probabilities for the next token.

## Parameters
- parameters are the numerical values a model learns during training to make predictions
- Think of them as the model's learned knowledge.
- these are like variables to an equation, whose result is the prediction
- these are increasing at an exponential scale

## Tokens
- Text is divided into smaller units called tokens.
- For Ex: "Transformers are powerful" might become ["Transform", "ers", " are", " powerful"]
- Each token gets a numerical ID.
- using exact word as tokens makes it easier to learn but leads to enormous vocabs with rare words omitted
- the above approach creates a manageable vocab and useful info for the NN in addition, elegently hands "word stems"
- frequently occuring words can be represented as single tokens, while rare words can be split into smaller pieces
- check the following tokenizer - "https://platform.openai.com/tokenizer"

## Illusion of memory
- Every call to an LLM is stateless
- We pass in the entire conversation so far in the input prompt, every time
- This gives the illusion that the LLM has memory - it apparently keeps the context of the conversation
- But this is a trick; it's a by-product of providing the entire conversation, every time
- An LLM just predicts the most likely next tokens in the sequence; if that sequence contains "My name is Ed" and later "What's my name?" then it will predict.. Ed!

- "Does that mean we have to pay extra each time for all the conversation so far"

For sure it does. And that's what we WANT. We want the LLM to predict the next tokens in the sequence, looking back on the entire conversation. We want that compute to happen, so we need to pay the electricity bill for it!

## Context window
- Max number of tokens that the model can consider when genertaing the next token, this includes the entire conversation upto that point
- the API cost is based on the number of input tokens and the number of output tokens