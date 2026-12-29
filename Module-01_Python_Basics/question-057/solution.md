import math

class Point:
      def __init__(self, x, y):
            self.x = x
            self.y = y

      def distance_from_origin(self):
            return math.sqrt(self.x**2 + self.y**2)

p1 = Point(3, 4)
p2 = Point(5,12)

print("x =", p1.x)
print("y= ", p1.y)
print("x= ",p2.x)
print("y = ",p2.y)
print("Distance from the origin of  p1 = ", p1.distance_from_origin())
print("Distance from the origin of p2 = ", p2.distance_from_origin())
