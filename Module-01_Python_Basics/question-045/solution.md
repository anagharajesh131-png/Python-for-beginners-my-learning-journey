with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\measurements.txt", "r") as file:
     measurements = []

     for line in file:
          if line.strip():
              number = float(line)
              measurements.append(number)

total = sum(measurements)
average = total / len(measurements)

print("Measurements =", measurements)
print("Sum = ", total)
print("Average= ", average)
