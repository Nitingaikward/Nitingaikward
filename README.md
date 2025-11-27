n = int(input("How many numbers to add? "))

total = 0

for i in range(n):
    num = int(input("Enter number: "))
    total += num

print("Total Sum:", total)
