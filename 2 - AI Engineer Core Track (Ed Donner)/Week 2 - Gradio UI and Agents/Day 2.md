# UI for LLMs (non-frontend people)
- Gradio, is a Open-source library by Huggingface for creating UI
- It is internally built on top of React.js

## Example
```py
import gradio as gr # oh yeah!

def shout(text):
    print(f"Shout has been called with input {text}")
    return text.upper()

gr.Interface(fn=shout, inputs="textbox", outputs="textbox", flagging_mode="never").launch()
```
- the above renders a input text box, one output box, clear and submit button
- shout is called with the input text when submit is clicked

## Streaming example
```py
import gradio as gr

def stream_gpt(prompt):
    messages = [
        {"role": "system", "content": system_message},
        {"role": "user", "content": prompt}
      ]
    stream = openai.chat.completions.create(
        model='gpt-6-luna',
        reasoning_effort='none',
        messages=messages,
        stream=True
    )
    result = ""
    for chunk in stream:
        result += chunk.choices[0].delta.content or ""
        yield result

message_input = gr.Textbox(label="Your message:", info="Enter a message for GPT-6 Luna", lines=7)
message_output = gr.Markdown(label="Response:")

view = gr.Interface(
    fn=stream_gpt,
    title="GPT", 
    inputs=[message_input], 
    outputs=[message_output], 
    examples=[
        "Explain the Transformer architecture to a layperson",
        "Explain the Transformer architecture to an aspiring AI engineer",
        ], 
    flagging_mode="never"
    )
view.launch()
```