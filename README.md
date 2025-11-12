# gemini_api
simple python to run gemini in terminal


copied directly from GEMINI API 

//
from google import genai

client = genai.Client()

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Explain how AI works in a few words",
)

print(response.text)
//

had to varify age in my google acct because api usage is limited by age

ran export GEMINI_API_KEY="MY_API_KEY_HERE" //this isn't saved anywhere and only works for the terminal sesh. if you want it elsewhere you have to set an env variable.

ran python3 api_terminal.py and it worked. 