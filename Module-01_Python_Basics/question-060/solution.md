import math

class vector:
    def __init__(self, *components):
        self.components = components

    def add(self, other) :
        result = []

        for a,b in zip(self.components, other.components):
            result.append(a+b)

        return vector(*result)

    def dot(self, other):
        result = 0

        for a,b in zip (self.components, other.components):
            result =+ a * b

        return result

    def magnitude(self):
        total = 0

        for component in self.components:
            total += component ** 2

        return math.sqrt (total)

v1 = vector(3,4)
v2 = vector(1,2)

v3 = v1.add(v2)

print("vector 1: ", v1.components)
print("Vector 2: ", v2.components)
print("Addition: ", v3.components)
print("Dot product: ", v1.dot(v2))
print("Magnitude of vector 1: ",v1.magnitude())
