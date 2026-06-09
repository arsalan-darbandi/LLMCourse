LLM Course Study Notes — Session 1
1. What is a Transformer?

A transformer is the underlying architecture — think of it as the blueprint or engine design
It is a type of neural network that uses a mechanism called attention to understand relationships between words in a sentence
The foundational paper that introduced transformers is called "Attention is All You Need" (2017)
A transformer itself is not something you interact with directly — it's the design behind the models you use

2. What is a Model?

A model is what you get when you take a transformer architecture and train it on data
Think of it like: transformer = engine design, model = the finished car you drive
Famous models built on transformer architecture include: BERT, GPT, GPT-2, T5, XLM, LUKE, and others
Each model was designed or trained differently for different purposes
You don't need to memorize all of them — understand what each category is good for, and look up specifics when needed

3. Evolution of Transformer Models (Timeline)

2018 — BERT and GPT arrived, marking a major leap in NLP
GPT-2 — improved text generation
T5 — versatile model handling multiple tasks
XLM — cross-lingual model for multiple languages
LUKE (2021) — improved entity understanding
The general trend: bigger models + more data = significantly better performance

More parameters means the model has more capacity to learn complex patterns
More training data means the model sees more examples and generalizes better



4. Types of Transformer Architectures
Encoder-Only (e.g. BERT)

Reads the entire input sentence bidirectionally — looks at all words at once, both left and right
Creates a rich vector representation of the full sentence
Best for understanding tasks: sentiment analysis, classification, question answering
Example use case: determining if a sentence is positive or negative

Decoder-Only (e.g. GPT, Claude)

Generates text one word at a time, looking only at previous words (unidirectional/left-to-right)
Uses masked self-attention — it cannot see future words, only past ones
Best for text generation tasks: writing, conversation, completing sentences
This is the architecture Claude uses for generating responses

Encoder-Decoder (e.g. T5)

Encoder reads and understands the full input (bidirectional)
Passes that understanding to the Decoder, which generates output word by word
Best for transformation tasks: translation, summarization, question answering where input and output are different forms
Example: encoder reads English sentence fully → decoder writes Spanish translation word by word

5. How the Encoder and Decoder Work (Technical Detail)

When a sentence enters the encoder, it is converted into a vector — a numerical representation of meaning
The encoder checks relationships between all words simultaneously — this is self-attention
The decoder also works with vectors, but uses a mask to block future words, forcing it to only look left
It predicts the next word based on what came before, then moves to the next word, and so on
In encoder-decoder models, the encoder's output feeds into the decoder to guide what it generates

6. Transfer Learning

Instead of training a model from scratch, you take a pretrained model and adapt it to your specific task
The pretrained model already learned language patterns from massive datasets
You then train it further on your own smaller dataset — this is called fine-tuning
Advantages:

Requires much less data than training from scratch
Faster to train
Generally better accuracy because the model already has foundational knowledge


Potential issue: you may inherit biases from the original training data
You can apply transfer learning to multiple models separately (e.g. fine-tune BERT and GPT on your data) and compare results to see which works best for your task
You cannot easily merge two fine-tuned models together — instead use an ensemble approach where both models run separately and their outputs are combined at the end

7. Real-World AI Systems

A real AI product is usually not just one model — it's a combination of multiple specialized models working together
For example, this conversation involves:

Speech recognition model — converts your voice to text
Language model (Claude) — understands the text and generates a response
Text-to-speech model — converts the response back to voice


Each company (Anthropic, OpenAI, Google) designs their own architecture — how these pieces are assembled and connected
Claude specifically is a decoder-only language model at its core, but operates within a larger system

8. Building Your Own AI System in the Future

If you want to build your own AI system without relying on existing providers:

Identify what tasks your system needs to do (speech recognition, text generation, summarization, etc.)
Find the best pretrained model for each task
Use transfer learning / fine-tuning to adapt each model to your specific data
Combine them into a unified architecture — your own system


You don't need to build transformer architecture from scratch — use existing pretrained models as your foundation

9. Key Mindset for Learning

You don't need to memorize every model or every detail right now
Focus on understanding the high-level concepts — what each architecture is good for
When you have a specific task in the future, search for the right model, then learn the specifics
You'll learn more through building than through memorizing