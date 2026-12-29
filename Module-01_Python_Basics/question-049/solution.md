data = []

with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\expt_1.txt", "r") as file:
    for line in file:
          value = float(line.strip())
          data.append(value)
with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\expt_2.txt","r") as file:
    for line in file:
         value = float(line.strip())
         data.append(value)

print(data)
count = len(data)
print(count)

total = sum(data)
mean = sum(data)/ len(data)
print("sum = ", total)
print("Mean = ", mean)

squared_differences = []

for value in data:
     difference = value - mean
     squared_difference = difference ** 2
     squared_differences.append(squared_difference)

variance = sum(squared_differences) / count
std = variance ** 0.5

print("Standard Deviation = ", std)
