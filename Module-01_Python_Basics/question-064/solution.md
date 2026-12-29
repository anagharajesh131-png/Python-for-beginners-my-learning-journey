import random

measurements = []

for i in range(200):
    value = random.uniform(0,1)
    measurements.append(value)

print("Measurements:", measurements)

mean = sum(measurements)/len(measurements)

print("Mean= ", mean)
