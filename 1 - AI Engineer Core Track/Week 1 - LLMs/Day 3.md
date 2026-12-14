# Types of LLMs
- **Base** - predicts the next token for text completion. ex: simple text completion. This is better for fine-tuning to learn a new skill.
Example: `GPT‑3.5‑base` → `"The quick brown fox"` → `"jumps over the lazy dog."`
- **Chat** - fined tuned for conversational instructions and speed. best for *interactive use cases* and creative content generation
Example: `ChatGPT` answering “How do I bake a cake?” with step‑by‑step recipe.
- **Reasoning** - generate step-by-step intermediate thought traces before answering complex logic, math, or coding problems, the amount of reasoning is called *reasoning budget*. Better for problem solving.
Example: solving `2+3*4` → “First, multiply 3*4 = 12, then add 2 = 14.”

- modern LLMs are sort of a hybrid between chat and reasoning based LLMs

## Frontier models and their chat products
- Open AI -> Models: "GPT" -> Chat: "ChatGPT"
- Anthropic -> Models: "Claude" -> Chat: "Claude"
- Google -> Models: "Gemini" -> Chat: "Gemini Advance"
- x.ai -> Models: "Grok" -> Chat: "DeepSeek"
- DeepSeek AI -> Models: "DeepSeek" -> Chat: "DeepSeek"

## Capabilities of Frontier Models
- **Synthesizing Information** - Answering a question in depth with a structured, well researched answer and often including a summary
- **Fleshing out a skeleton** - From a couple of notes, building out a well crafted email, or a blog post, and iterating on it with you until perfect
- **Coding** - The ability to write and debug code is remarkable; for overtaken stackoverflow as the resource for engineers

## Limitations of Frontier Models
- **Specialized domains** - Most are not phd level, but closing in
- **Recent Events** - Limited knowledge beyond training cut-off date
- **Can Confidently make mistakes** - some curious blind spots, can jump to conclusion when coding