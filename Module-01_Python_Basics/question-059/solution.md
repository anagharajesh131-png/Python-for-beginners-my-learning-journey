import statistics

class Experiment:

     def __init__(self, name, date):
          self.name = name
          self.date = date
          self.measurements = []

     def add_measurement(self,value):
          self.measurements.append(value)

     def mean(self):
          return sum(self.measurements) / len(self.measurements)

     def standard_deviation(self):
          return statistics.stdev(self.measurements)

     def summary(self):
          print("Experiment : ", self.name)
          print("date: ", self.date)
          print("Measurements; ", self.measurements)
          print("Mean: ", self.mean())
          print("Standard deviation: ",self.standard_deviation())

exp1 = Experiment("Aerosol Experiment", "2026-09-04")

exp1.add_measurement(121.5)
exp1.add_measurement(54.2)
exp1.add_measurement(93.7)
exp1.add_measurement(72.1)
exp1.add_measurement(87.9)

exp1.summary()
