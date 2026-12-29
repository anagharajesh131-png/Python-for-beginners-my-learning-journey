import statistics

class dataseries:

    def __init__(self, measurements):
        self.measurements = measurements

    def mean(self):
        return statistics.mean(self.measurements)

    def std(self):
        return statistics.stdev(self.measurements)
    
    def minimum(self):
        return min(self.measurements)

    def maximum(self):
        return max(self.measurements)

    def find_outliers(self,k):
        mean = self.mean()
        std = self.std()

        lower = mean - k * std
        upper = mean + k * std

        outliers = []

        for value in self.measurements:
            if value < lower or value > upper:
                outliers.append(value)

        return outliers

    def cleaned_data(self,k):
        mean = self.mean()
        std = self.std()

        lower = mean - k * std
        upper = mean + k * std

        cleaned = []

        for value in self.measurements:
            if lower <= value <= upper:
                cleaned.append(value)

        return cleaned
data = [10,11,10,12,11,10,16,13,64,90]

series = dataseries(data)

print("Mean: ", series.mean())
print("Standard deviation: ", series.std())
print("Minimum: ", series.minimum())
print("Maximum: ", series.maximum())

print("Outliers: ", series.find_outliers(1))

print("Cleaned data: ", series.cleaned_data(1))
