measurements = []

while True:
    user_input = input("Enter measurement (or 'done' to finish): ")

    if user_input.lower() == "done":
        break

    try:
        measurement = float(user_input)

    except ValueError:
        print("Measurement must be non-negative.")
        continue

    if measurement < 0:
        print("Measurement must be non-negative.")
        continue

    measurements.append(measurement)

print("Measurements: ", measurements)
