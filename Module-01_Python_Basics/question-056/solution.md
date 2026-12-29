defaults = {
    "temperature": 273,
    "Pressure": 1.0,
    "instrument": "unknown"
}

config = {}

try:
    with open("config.txt", "r") as file:
        for line in file:
            line = line.strip()

            if line == "":
                continue

            try:
                key, value = line.split("=", 1)
                key = key.strip()
                value = value.strip()
                config[key] = value
            except ValueError:
                print("Ignoring invalid configuration line:", line)

except FileNotFoundError:
    print("Configuration file not found. Using default values.")

except Exception as e:
    print("Configuration error:", e)

temperature = config.get("temperature", defaults["temperature"])
pressure = config.get("pressure", defaults["Pressure"])
instrument = config.get("instrument", defaults["instrument"])

print("Temperature:", temperature)
print("Pressure:", pressure)
print("Instrument:", instrument)
