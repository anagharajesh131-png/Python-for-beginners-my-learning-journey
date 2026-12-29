n = int(input("How many numbetrs?  "))

with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\module 1\results.txt", "w") as file:
    for i in range(n):
        number = input(f"Enter number {i+1} :  ")
        file.write(number + "\n")


print("numbers written to result.txt")





first_number = float(input("Enter first number =  "))
difference = float(input("Enter the difference: "))
n = int(input("How many numbers? "))

with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\module 1\results.txt", "w") as file:
    for i in range(n):
        number = first_number + i * difference
        file.write(str(number) + "\n")


print("numbers written to result.txt")
