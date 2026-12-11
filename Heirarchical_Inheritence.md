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
~~~
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age
class Employee(Details):
    def __init__(self, name, age, emp_id, department):
        super().__init__(name, age)
        self.emp_id = emp_id
        self.department = department
    def display_employee(self):
        print("\nEmployee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.emp_id)
        print("Department:", self.department)
class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def display_patient(self):
        print("\nPatient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

emp_name = input("Enter Employee Name: ")
emp_age = int(input("Enter Employee Age: "))
emp_id = input("Enter Employee ID: ")
department = input("Enter Department: ")

pat_name = input("\nEnter Patient Name: ")
pat_age = int(input("Enter Patient Age: "))
patient_id = input("Enter Patient ID: ")
disease = input("Enter Disease: ")

employee = Employee(emp_name, emp_age, emp_id, department)
patient = Patient(pat_name, pat_age, patient_id, disease)

employee.display_employee()
patient.display_patient()
~~~
## Sample Output
<img width="542" height="653" alt="image" src="https://github.com/user-attachments/assets/b6802ead-111b-4da5-893d-11c3bf3ea2d2" />

