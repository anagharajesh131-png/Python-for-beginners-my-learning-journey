sample_ids = ["S101", "S102", "S103", "S101", "S102", "S104"]
unique_ids = []

for sample in sample_ids:
    if sample not in unique_ids:
        unique_ids.append(sample)

print("Unique IDs =  ", unique_ids)
