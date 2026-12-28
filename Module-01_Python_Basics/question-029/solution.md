def eval_poly(coeffs,x):
    total = 0

    for power in range(len(coeffs)):
        total = total + coeffs[power] * (x** power)

    return total

coeffs = []

degree = int(input("Enter the degree of the polynomial:  "))

print("Enter the coefficients:  ")

for i in range(degree+1):
    coefficient = float(input(f"Coefficient a{i}: "))
    coeffs.append(coefficient)

num_points = int(input("How many x values do you want to evaluate?  "))

for  i in range(num_points):
    x = float(input("Enter x: "))
    result = eval_poly(coeffs, x) 
    print(f" P({x}) = {result}")
