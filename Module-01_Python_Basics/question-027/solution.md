def stats(nums):

    total = 0
    min_value = nums[0]
    max_value = nums[0]

    for num in nums:
        total = total + num

        if num < min_value:
            min_value = num

        if num> max_value:
            max_value = num

    mean = total / len(nums)

    return mean, min_value, max_value

readings = [12, 18, 15, 20, 17]

mean, minimum, maximum = stats(readings)

print(f"mean = {mean:.2f}")
print(f"minimum = {minimum}")
print(f"maximum = {maximum}")
