file_path = r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\measurements.txt"

try:
     with open(file_path, "r") as file:
            content = file.read()
            print(content)


except FileNotFoundError:
    print("Error.File not found. Please check the filename.")

except Exception as e:
    print("Error:An unexpected error occured.")
    print("Details: ", e)
