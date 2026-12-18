
import tkinter as tk
from tkinter import messagebox
import requests

# Enter your OpenWeatherMap API key
API_KEY = "YOUR_API_KEY"

def get_weather():
    city = city_entry.get().strip()

    if not city:
        messagebox.showwarning("Warning", "Please enter a city name")
        return

    url = "https://api.openweathermap.org/data/2.5/weather"

    params = {
        "q": city,
        "appid": API_KEY,
        "units": "metric"
    }

    try:
        response = requests.get(url, params=params, timeout=10)
        response.raise_for_status()

        data = response.json()

        temperature = data["main"]["temp"]
        humidity = data["main"]["humidity"]
        wind_speed = data["wind"]["speed"]
        condition = data["weather"][0]["description"].title()

        result_label.config(
            text=f"""
City: {data['name']}

Temperature: {temperature} °C

Weather: {condition}

Humidity: {humidity} %

Wind Speed: {wind_speed} m/s
"""
        )

    except requests.exceptions.HTTPError:
        messagebox.showerror(
            "Error", "City not found or API key is invalid"
        )

    except requests.exceptions.RequestException:
        messagebox.showerror(
            "Error", "Unable to connect. Check your internet."
        )

# Main window
root = tk.Tk()
root.title("Weather Forecast Application")
root.geometry("400x450")
root.configure(bg="lightblue")

# Heading
heading = tk.Label(
    root,
    text="Weather Forecast",
    font=("Arial", 22, "bold"),
    bg="lightblue"
)
heading.pack(pady=20)

# City input
city_label = tk.Label(
    root,
    text="Enter City Name:",
    font=("Arial", 13),
    bg="lightblue"
)
city_label.pack(pady=5)

city_entry = tk.Entry(
    root,
    font=("Arial", 14),
    justify="center"
)
city_entry.pack(pady=10)

# Search button
search_button = tk.Button(
    root,
    text="Get Weather",
    font=("Arial", 12, "bold"),
    command=get_weather,
    bg="white"
)
search_button.pack(pady=15)

# Weather result
result_label = tk.Label(
    root,
    text="Weather details will appear here",
    font=("Arial", 12),
    bg="lightblue",
    justify="left"
)
result_label.pack(pady=20)

root.mainloop()
