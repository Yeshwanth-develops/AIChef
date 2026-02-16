# AIChef
The app then uses AI to intelligently generate a relevant and structured recipe.

🚀 The Idea

The core concept behind the application: “Tell the app what ingredients you have, and it tells you what you can cook.”

Instead of manually searching online or browsing through multiple recipes, users can simply,Type the ingredients they have or Upload an image of the ingredients.
The app then uses AI to intelligently generate a relevant and structured recipe.


🧠 How It Works

The application combines mobile development with generative AI capabilities:

1️⃣ User Input

Users provide ingredient information via:
Text input field
Image upload

2️⃣ Image Processing (If Image is Given)

The image is processed and ingredients are identified.
The extracted ingredient list is formatted into a structured prompt.

3️⃣ Gemini API Integration

The processed ingredient list is sent to the Gemini API.
Carefully engineered prompts guide the model to generate:
Recipe title
Ingredients list
Step-by-step cooking instructions
Optional cooking tips

4️⃣ Recipe Generation

The AI returns a structured, context-aware recipe tailored specifically to the given ingredients.

📱 Tech Stack

Frontend: Flutter

AI Engine: Gemini API

Language: Dart

Prompt Engineering: Custom structured prompts for consistent output
