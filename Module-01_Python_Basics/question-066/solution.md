
def bubble_sort(numbers):
    n = len(numbers)
    comparisons = 0
    swaps = 0

    for i in range(n - 1):
        for j in range(n - i - 1):
            comparisons += 1

            if numbers[j] > numbers[j + 1]:
                numbers[j], numbers[j + 1] = numbers[j + 1], numbers[j]
                swaps += 1

    return numbers, comparisons, swaps


def selection_sort(numbers):
    n = len(numbers)
    comparisons = 0
    swaps = 0

    for i in range(n - 1):
        min_index = i

        for j in range(i + 1, n):
            comparisons += 1

            if numbers[j] < numbers[min_index]:
                min_index = j

        if min_index != i:
            numbers[i], numbers[min_index] = numbers[min_index], numbers[i]
            swaps += 1

    return numbers, comparisons, swaps


# Driver program

numbers = list(map(int, input("Enter numbers separated by spaces: ").split()))

print("Original list:", numbers)

print("\nChoose sorting method:")
print("1. Bubble Sort")
print("2. Selection Sort")

choice = input("Enter your choice (1/2): ")

if choice == "1":
    result, comparisons, swaps = bubble_sort(numbers.copy())
    method = "Bubble Sort"

elif choice == "2":
    result, comparisons, swaps = selection_sort(numbers.copy())
    method = "Selection Sort"

else:
    print("Invalid choice!")
    result = None

if result is not None:
    print("\nSorting method:", method)
    print("Sorted list:", result)
    print("Number of comparisons:", comparisons)
    print("Number of swaps:", swaps)
    print("Total counted operations:", comparisons + swaps)
