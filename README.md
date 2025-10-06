# Codsoft-internship-task
Task-1
# Simple calculator

a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

print("Select operation: +, -, *, /")
op = input("Enter operator: ")

if op == '+':
    print("Result =", a + b)
elif op == '-':
    print("Result =", a - b)
elif op == '*':
    print("Result =", a * b)
elif op == '/':
    if b == 0:
        print("Cannot divide by zero!")
    else:
        print("Result =", a / b)
else:
    print("Invalid operator!")
