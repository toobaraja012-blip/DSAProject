class Node:
    def __init__(self, day, temp, humidity, rainfall):
        self.day = day
        self.temp = temp
        self.humidity = humidity
        self.rainfall = rainfall
        self.next = None

class WeatherForecast:
    def __init__(self):
        self.head = None

    def add_forecast(self, day, temp, humidity, rainfall):
        new_node = Node(day, temp, humidity, rainfall)
        if not self.head:
            self.head = new_node
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = new_node

    def display_forecasts(self):
        current = self.head
        while current:
            print(f"Day {current.day}: Temp={current.temp}°C, Humidity={current.humidity}%, Rainfall={current.rainfall}mm")
            current = current.next

    def delete_forecast(self, day):
        current = self.head
        prev = None
        while current and current.day != day:
            prev = current
            current = current.next
        if current:
            if prev:
                prev.next = current.next
            else:
                self.head = current.next
            print(f"Forecast for Day {day} deleted.")
        else:
            print(f"No forecast found for Day {day}.")


# Demo
wf = WeatherForecast()
wf.add_forecast(1, 30, 60, 5)
wf.add_forecast(2, 32, 55, 0)
wf.add_forecast(3, 28, 70, 10)
wf.display_forecasts()
wf.delete_forecast(2)
wf.display_forecasts()
