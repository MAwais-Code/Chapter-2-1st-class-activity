# BMI Calculator Program

# Taking input from user
weight = float(input("Enter your weight in kilograms (kg): "))
height = float(input("Enter your height in meters (m): "))

# Calculating BMI
bmi = weight / (height ** 2)

# Display BMI
print("Your BMI is:", round(bmi, 2))

# BMI Classification
if bmi < 18.5:
    print("Category: Underweight")
elif bmi >= 18.5 and bmi < 25:
    print("Category: Normal weight")
elif bmi >= 25 and bmi < 30:
    print("Category: Overweight")
else:
    print("Category: Obese")
