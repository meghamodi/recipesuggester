A simple React app that integrates with OpenAI’s API to suggest recipes.
Users can ask for vegan, low-carb, or high-protein recipes, and even adjust servings dynamically.

🚀 Getting Started

This project was bootstrapped with Create React App
.

1. Clone the Repository
git clone <your-repo-url>
cd recipesuggester

2. Install Dependencies
npm install

3. Set Up Environment Variables

Create a .env file in the root of your project and add your OpenAI API key:

REACT_APP_CHATAPI_KEY=sk-xxxxxxxxxxxxxxxxxx
REACT_APP_CHATAPI_URL=https://api.openai.com/v1/chat/completions


⚠️ Make sure there are no spaces around the = sign.
Never commit your .env file to GitHub.

4. Run the App
npm start


This will open http://localhost:3000
 in your browser.