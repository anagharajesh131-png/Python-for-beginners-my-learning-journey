class rectangle:
    """Represent a rectangle and provide its basic measurements."""

    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
          return self.width * self.height

    def perimeter(self):
          return 2 * (self.width + self.height)

r1 = rectangle(5, 3)
r2 = rectangle(6,7)
print("width of rectangle 1 = ", r1.width)
print("height of rectangle 1 = ", r1.height)
print("Area of rectangle 1 = ", r1.area())
print("Perimeter of rectangle 1 = ", r1.perimeter())
print("width of rectangle 2 = ", r1.width)
print("height of rectangle 2= ", r1.height)
print("Area of rectangle 2= ", r1.area())
print("Perimeter of rectangle 2 = ", r1.perimeter())
