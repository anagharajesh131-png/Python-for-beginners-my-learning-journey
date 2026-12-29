A = {"S1", "S2", "S3", "S4", "S5"}
B = { "S2", "S3", "S5", "S6"}
C = {"S3", "S5"}

all_three = A & B & C
at_least_one = A | B | C
exactly_one = (A-B-C) | (B-A-C) | (C-A-B)

print("positive for all three:  ", all_three)
print("Positive for at least one: ", at_least_one)
print("Positive for exactly one: ", exactly_one)
