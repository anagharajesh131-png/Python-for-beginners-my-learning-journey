import utilis

temperature = 25
print("temperature in kelvin: ", utilis.celsius_to_kelvin(temperature))

number = 5
print("Factorial: ", utilis.factorial(number))

number = 17
print("Is prime: ", utilis.is_prime(number))


def celsius_to_kelvin(celsius):
    return celsius + 273.15

def factorial (n):
    result = 1

    for i in range(1, n +1):
        result = result * i

    return result

def is_prime(n):
    if n <2:
        return False

    for i in range(2,n):
        if n % i == 0:
            return False

    return True
