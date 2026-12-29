experiments = {
    "EXP001": {
        "date": "2026-08-01",
        "researcher": "Anagha",
        "samples": ["S1", "S2", "S3"]
    },
    "EXP002": {
        "date": "2026-08-02",
        "researcher": "Rahul",
        "samples": ["S4", "S5"]
    }
}

experiments["EXP003"] = {
    "date": "2026-08-03",
    "researcher": "Devi",
    "samples": ["S6", "S7", "S8"]
}

experiment_ID = input("Enter experiment ID:  ")

if experiment_ID in experiments:
   print("Samples: ", experiments[experiment_ID]["samples"])
else:
  print("Experiment not found")

total_samples = 0

for experiment in experiments:
    total_samples = total_samples + len (experiments[experiment]["samples"])

print("Total samples:", total_samples)
