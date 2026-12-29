def read_int(prompt):
    while True:
        try:
            value = int(input(prompt))
            return value
        except ValueError:
            print("Invalid input. Please enter an integer: ")

number = read_int("Enter an inetger:  ")
print("You entered : ", number)
