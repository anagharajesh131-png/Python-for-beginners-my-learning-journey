def celsius_to_kelvin(c):
    return c + 273.15

def kelvin_to_celsius(k):
    return k - 273.16

def inch_to_cm(inch):
    return inch * 2.54

def cm_to_inch(cm):
    return cm /2.54

print("Unit converter")
print("1. Celsius to Kelvin")
print("2. Kelvin to Celsius")
print("3. Inch to centimeter")
print("4. Centimeter to Inch")

choice = int(input("Enter your choice (1-4): "))

if choice == 1:
    c = float(input("Enter temperature in celsius: "))
    print(f" {c} degree celsius = {celsius_to_kelvin(c):.2f} K")

elif choice == 2:
    k = float(input("Enter temperature in Kelvin:  "))
    print(f" {k} K = {kelvin_to_celsius(k):.2f} degree celsius")

elif choice == 3:
    inch = float(input("Enter length inches:  "))
    print(f" {inch} inches = {inch_to_cm(inch):.2f} cm")

elif choice ==4:
    cm =float(input("Enter length in centimeters:  "))
    print(f" {cm} cm = {cm_to_inch(cm):.2f} inches")

else:
    print("Invalid choice")
