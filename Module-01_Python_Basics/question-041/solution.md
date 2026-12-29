atomic_masses = {
    "H" : 1.0008, 
    "He": 4.003, 
    "C" : 12.011,
    "O" : 15.999,
    "Fe": 55.845
    }

symbol = input("Enter element symbol: ")

if symbol in atomic_masses:
    print("Atomic mass = ", atomic_masses[symbol])

else:
    print("Element not found")
