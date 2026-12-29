with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\data.txt", "r") as file:
     data = []

     for line in file:
          values = line.strip().split(",")
          row = []

          for value in values:
               row.append(float(value))

          data.append(row)        

print("Data = ", data)
print("Number of rows: ", len(data))
print("Number of columns: ", len(data[0]))
