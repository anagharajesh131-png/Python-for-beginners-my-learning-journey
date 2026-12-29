data = []

with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\all data.txt", "r") as file:
    for line in file:
        line = line.strip()

        if line == "":
            continue

        try:
            value = float(line)
        except ValueError:
            continue

        data.append(value)

with open (r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\cleaned.txt", "w") as file:

    for value in data:
        file.write(str(value) + "\n")  
