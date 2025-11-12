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