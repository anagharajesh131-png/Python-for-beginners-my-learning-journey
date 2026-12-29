measurements = []

n = int(input("How many measurements: "))

for i in range(n):
    value = float(input(f" Enter measurements {i+1}:  "))
    measurements.append(value)


count = len(measurements)
total = sum(measurements)
average = total / count

print("Measurements = ", measurements)
print("Count = ", count)
print("Sum = ", total)
print("Average=  ", average)
