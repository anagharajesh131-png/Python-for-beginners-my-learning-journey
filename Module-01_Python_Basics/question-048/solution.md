with open (r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\log.txt","r") as file:
    with open(r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial\module 1\errors.txt", "w") as error_file:

         for line in file:
             if "ERROR" in line:
                 error_file.write(line)


print("ERROR lines have been written to errors.txt")
