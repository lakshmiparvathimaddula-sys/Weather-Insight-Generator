#  AI Weather Agent

AI Weather Agent is a real-time weather intelligence application built using Streamlit, OpenWeather API, and Groq LLM. It retrieves live weather data, analyzes temperature, humidity, and weather conditions, and provides AI-generated insights, outfit recommendations, and activity suggestions through an interactive and user-friendly interface.

---

##  Features

* Real-time weather information by city
* Current temperature display
* Humidity monitoring
* Weather condition analysis
* Smart weather rating system
* AI-powered weather insights using Groq LLM
* Outfit recommendations based on weather
* Activity suggestions for current conditions
* Clean and interactive Streamlit interface

---

##  Technologies Used

* Python
* Streamlit
* OpenWeather API
* Groq API
* Requests Library

---

## Required Libraries

Install the required dependencies:

```bash
pip install streamlit requests groq
```

Or create a `requirements.txt` file:

```txt
streamlit
requests
groq
```

---

##  Project Structure

```text
AI-Weather-Agent/
│
├── app.py
├── requirements.txt
├── README.md
└── .env (optional)
```

---

##  Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Weather-Agent.git
cd AI-Weather-Agent
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API Keys

Replace the API keys in `app.py` with your own credentials:

```python
API_KEY = "YOUR_OPENWEATHER_API_KEY"

client = Groq(
    api_key="YOUR_GROQ_API_KEY"
)
```

### 4. Run the Application

```bash
streamlit run app.py
```

### 5. Open in Browser

Streamlit will automatically launch the application at:

```text
http://localhost:8501
```

---

##  How It Works

1. User enters a city name.
2. The application fetches live weather data from OpenWeather API.
3. Weather metrics such as temperature, humidity, and conditions are displayed.
4. A weather rating is generated based on current conditions.
5. Groq LLM analyzes the weather data and provides:

   * Weather insights
   * Outfit recommendations
   * Activity suggestions

---

##  Sample Output

```text
Hyderabad

 Temperature: 29°C
 Humidity: 65%
 Condition: Clear Sky

Weather Rating:  Perfect

AI Insight:
• Pleasant weather for outdoor activities.
• Light cotton clothing recommended.
• Great day for walking or sightseeing.
```

---

##  Future Enhancements

* 5-Day Weather Forecast
* Automatic Location Detection
* Weather Charts and Visualizations
* Voice-Based Weather Queries
* Multi-Language Support
* Weather Alerts and Notifications
* Historical Weather Analysis

---

##  Author

Developed as a Real-Time AI Weather Intelligence Project using Streamlit, OpenWeather API, and Groq LLM.

---

##  License

This project is intended for educational and learning purposes. Feel free to modify and enhance it according to your requirements.
