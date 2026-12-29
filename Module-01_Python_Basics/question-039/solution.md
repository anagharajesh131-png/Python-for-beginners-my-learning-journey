labels = ["A", "B", "A", "C", "B", "A", "C", "A", "B","B","A"]

frequency = {}

for label in labels:
    if label in frequency:
        frequency[label] = frequency [label] + 1
    else:
        frequency[label] = 1

print("Frequency = ", frequency)
