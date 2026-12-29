import os

folder_path = r"C:\Users\anagha rajesh\OneDrive\Desktop\python tutorial"

filenames = ["expt_1.txt", "expt_2.txt", "expt_3.txt"]

with open("error_log.txt", "w") as log_file:

    for filename in filenames:

        file_path = os.path.join(folder_path, filename)

        try:
            with open(file_path, "r") as file:
                data = []

                for line in file:
                    value = float(line.strip())
                    data.append(value)

            average = sum(data) / len(data)

            print(filename, "Average = ", average)

        except Exception as e:
            print("Error processing", filename)
            print("Reason: ", e)

            log_file.write(filename + ":" + str(e) + "\n")
