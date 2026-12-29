import math

points = [(3,8), (6,12), (20,15)]

distances = []

for x, y in points:
    distance = math.sqrt(x **2 + y**2)
    distances.append(distance)

print("Distances =  ", distances)
