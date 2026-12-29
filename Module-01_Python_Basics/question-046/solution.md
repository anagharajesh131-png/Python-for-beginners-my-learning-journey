n = int(input("How many numbetrs?  "))

with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\module 1\results.txt", "w") as file:
    for i in range(n):
        number = input(f"Enter number {i+1} :  ")
        file.write(number + "\n")


print("numbers written to result.txt")
