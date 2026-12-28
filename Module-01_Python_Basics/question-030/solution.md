def f(x):
    return x**2 + 1

def g(x):
    return 2 * x

def compose(f, g, x):
    return f(g(x))

num_tests = int(input("How many values of x you want to test?  "))

for i in range(num_tests):
    x= float(input("Enter x: "))
    result = compose(f, g, x)
    print(f" f(g({x})) = {result}")
