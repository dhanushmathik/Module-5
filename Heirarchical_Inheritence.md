# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
Add code here
```
class Person:
    def get_data(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))

    def display_data(self):
        print("Name:", self.name)
        print("Age:", self.age)


class Employee(Person):
    def get_employee(self):
        self.get_data()
        self.salary = float(input("Enter Salary: "))

    def display_employee(self):
        self.display_data()
        print("Salary:", self.salary)


class Patient(Person):
    def get_patient(self):
        self.get_data()
        self.disease = input("Enter Disease: ")

    def display_patient(self):
        self.display_data()
        print("Disease:", self.disease)


e = Employee()
p = Patient()

print("Enter Employee Details:")
e.get_employee()

print("\nEnter Patient Details:")
p.get_patient()

print("\nEmployee Details:")
e.display_employee()

print("\nPatient Details:")
p.display_patient()
```
## Sample Output
```
Enter Employee Details:
Enter Name: Rahul
Enter Age: 30
Enter Salary: 25000

Enter Patient Details:
Enter Name: Priya
Enter Age: 25
Enter Disease: Fever

Employee Details:
Name: Rahul
Age: 30
Salary: 25000.0

Patient Details:
Name: Priya
Age: 25
Disease: Fever


