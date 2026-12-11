# demo-learning
#first chage
# Program to calculate Mean, Median and Mode

data = [10, 20, 20, 30, 40, 20, 50]

# -------- Mean --------
total = 0
for x in data:
    total = total + x

mean = total / len(data)

# -------- Median --------
# Sort the data manually
for i in range(len(data)):
    for j in range(i + 1, len(data)):
        if data[i] > data[j]:
            data[i], data[j] = data[j], data[i]

n = len(data)

if n % 2 == 1:
    median = data[n // 2]
else:
    median = (data[n // 2 - 1] + data[n // 2]) / 2

# -------- Mode --------
max_count = 0
mode = data[0]

for i in range(len(data)):
    count = 0

    for j in range(len(data)):
        if data[i] == data[j]:
            count = count + 1

    if count > max_count:
        max_cpytount = count
        mode = data[i]

# Display results
print("Data:", data)
print("Mean =", mean)
print("Median =", median)
print("Mode =", mode)
