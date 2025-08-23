import requests
from flask import Flask, request, render_template_string

app = Flask(__name__)

API_KEY = "YOUR_API_KEY"  # Get a free API key from https://openweathermap.org/api

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Weather App</title>
</head>
<body>
    <h1>Weather App</h1>
    <form method="post">
        <input type="text" name="city" placeholder="Enter city name" required>
        <button type="submit">Get Weather</button>
    </form>
    {% if weather %}
        <h2>Weather in {{ city }}:</h2>
        <p>Temperature: {{ weather['temp'] }}°C</p>
        <p>Condition: {{ weather['description'] }}</p>
    {% endif %}
</body>
</html>
"""

@app.route("/", methods=["GET", "POST"])
def home():
    weather = None
    city = None
    if request.method == "POST":
        city = request.form.get("city")
        if city:
            url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric"
            try:
                response = requests.get(url, timeout=5)
                data = response.json()
                if response.status_code == 200:
                    weather = {
                        "temp": data["main"]["temp"],
                        "description": data["weather"][0]["description"]
                    }
                else:
                    weather = {"temp": "N/A", "description": "City not found"}
            except Exception:
                weather = {"temp": "N/A", "description": "Error fetching data"}
    return render_template_string(HTML_TEMPLATE, weather=weather, city=city)

if __name__ == "__main__":
    app.run(debug=True)
