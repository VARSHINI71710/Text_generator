🌟 Local AI Text Generator

A simple Python project to generate poems, stories, explanations, and more using Hugging Face Transformers models like Falcon-7B-Instruct or GPT-Neo. The project includes a Gradio frontend for interactive usage in the browser. 🚀

✨ Features

📝 Generate creative text such as:

Poems

Short stories

Explanations of concepts

Motivational quotes

💻 Lightweight models (like GPT-Neo 125M) for CPU-friendly execution

⚡ Optionally use large models like Falcon-7B-Instruct (requires GPU)

🌐 Interactive web interface using Gradio

🧪 Easy to add new prompts for testing

🛠 Requirements

Python 3.10+

Pip packages:

pip install transformers torch gradio sentencepiece accelerate --quiet


⚠️ Large models like Falcon-7B-Instruct require GPU with high VRAM and accelerate.

🚀 Usage

Clone the repository (or download the code)

Install dependencies:

pip install -r requirements.txt


Run the main script:

python local_text_generator.py


Open the Gradio interface in your browser (URL shown in terminal) 🌐

🧠 Example Prompts

"Write a poem about father." 👨‍👧

"Tell a story about a girl who becomes a scientist." 👩‍🔬

"Explain artificial intelligence in simple words." 🤖

"Write a short story about a brave boy who travels to space." 🚀

"Give a motivational quote for students." 🎓

✨ Sample Output

Prompt: Write a poem about father.

Output:

A father's hands, so strong and kind,
Guiding me gently, with heart and mind.
Through every storm, through darkest night,
He is my courage, my guiding light.
Lessons of life, he silently imparts,
Forever cherished in our hearts.

⚙️ Notes

CPU-friendly models (e.g., GPT-Neo 125M) work smoothly in VS Code without GPU. 💻

Large models like Falcon-7B-Instruct may require GPU and torch_dtype=torch.float16. ⚡

You can adjust parameters in generate_text():

max_length → max number of tokens generated ⏳

temperature → creativity (higher = more creative) 🎨

top_p → nucleus sampling

repetition_penalty → avoid repeating phrases 🔁
