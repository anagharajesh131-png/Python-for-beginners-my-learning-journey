class polynomial:

       def __init__(self, coefficients):
              self.coefficients = coefficients

       def evaluate(self,x):
              result = 0

              for power, coefficient in enumerate(self.coefficients):
                     result += coefficient * x**power

              return result

       def add(self, other):
              result = []

              for a,b in zip(self.coefficients, other.coefficients):
                     result.append(a + b)

              return polynomial(result)

       def __str__(self):
              terms = []

              for power, coefficient in enumerate(self.coefficients):
                    if coefficient == 0:
                            continue

                    if power ==0:
                            term = str(coefficient)

                    elif power == 1:
                            term = str(coefficient) + "x^" + str(power)

                    else:
                          term = str(coefficient) + "x^" + str(power)


                    terms.append(term)

              return " + ".join (reversed(terms))

p1 = polynomial([4, 3, 2])
p2 = polynomial([1, 5, 3])

print("polynomial 1: " , p1)
print("polynomial 2: " , p2)

print("P1 at x = 2: ", p1.evaluate(2))

p3 = p1.add(p2)

print("Addition: ", p3)
