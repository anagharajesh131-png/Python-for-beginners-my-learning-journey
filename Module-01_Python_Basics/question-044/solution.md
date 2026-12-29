data = [
    {"name": "A", "temperature": 25.2, "pressure": 1.2},
    {"name": "B", "temperature": 28.5, "pressure": 1.5},
    {"name": "C", "temperature": 22.1, "pressure": 1.1},
    {"name": "D", "temperature": 30.0, "pressure": 1.8}
]


def filter_rows(data, column, threshold):
    result = []

    for row in data:
        if row[column] > threshold:
            result.append(row)

    return result


def sort_by_column(data, column):
    return sorted(data, key=lambda row: row[column])


def column_statistics(data, column):
    values = []

    for row in data:
        values.append(row[column])

    count = len(values)
    total = sum(values)
    average = total / count
    minimum = min(values)
    maximum = max(values)

    return count, total, average, minimum, maximum


# Filtering
filtered = filter_rows(data, "temperature", 25)
print("Filtered rows:")
print(filtered)


# Sorting
sorted_data = sort_by_column(data, "temperature")
print("\nSorted data:")
print(sorted_data)


# Statistics
stats = column_statistics(data, "temperature")
print("\nStatistics:")
print(stats)
