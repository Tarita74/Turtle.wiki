import requests
from azure.cognitiveservices.vision.computervision import ComputerVisionClient
from azure.cognitiveservices.vision.computervision.models import OperationStatusCodes
from azure.cognitiveservices.vision.computervision.models import VisualFeatureTypes
from msrest.authentication import CognitiveServicesCredentials
import openai

# Azure Computer Vision credentials
azure_subscription_key = "your_azure_subscription_key"
azure_endpoint = "your_azure_endpoint"

# OpenAI API credentials
openai.api_key = "your_openai_api_key"
engine_id = "text-davinci-002"  # GPT-4 engine

# Initialize the Azure Computer Vision client
credentials = CognitiveServicesCredentials(azure_subscription_key)
computervision_client = ComputerVisionClient(azure_endpoint, credentials)

# Define a function to recognize logos using Azure Computer Vision
def recognize_logo(image_url):
    result = computervision_client.analyze_image(
        image_url, visual_features=[VisualFeatureTypes.brands]
    )
    brands = result.brands
    if brands:
        return brands[0].name
    return "No logo detected."

# Define a function to ask questions using ChatGPT 4.0 Turbo
def ask_question(prompt):
    response = openai.Completion.create(
        engine=engine_id,
        prompt=prompt,
        max_tokens=50
    )
    return response.choices[0].text.strip()

# URL of the image containing the logo you want to recognize
image_url = "URL_TO_YOUR_IMAGE"

# Recognize the logo using Azure Computer Vision
recognized_logo = recognize_logo(image_url)

# Ask questions about the recognized logo using ChatGPT 4.0 Turbo
if recognized_logo != "No logo detected.":
    prompt = f"What brand does the logo '{recognized_logo}' belong to?"
    brand_question = ask_question(prompt)
    prompt = f"To which company does the logo '{recognized_logo}' belong?"
    company_question = ask_question(prompt)
    isin_question = ask_question(f"What is the ISIN of the company represented by the logo '{recognized_logo}'?")

    print("Logo Recognition:", recognized_logo)
    print("Question 1:", brand_question)
    print("Question 2:", company_question)
    print("Question 3:", isin_question)
else:
    print("No logo detected in the provided image.")
