# SDA-LAB-06-Cohesion-Refactoring
Read me .md


# Student Information

 Student Name: Muqaddas Majeed <br>
 Roll Number: 2025-SE-17 <br>
 Course: Software Design & Architecture  <br>
 Semester: 3rd Semester   <br>
 Lab: Architectural Refactoring & Cohesion Analysis  <br>


## 2. High-Cohesion Grouping

| Class | Attributes | Operations | Cohesion |
|---|---|---|---|
| StudentManagement | studentName, studentRollNo, roomNumber | assignRoomToStudent(), issueGymMembershipCard() | Informational |
| MessManagement | breakfastMenu, vegetableStockKg | cookDailyBreakfast(), orderVegetablesFromMarket() | Informational |
| FinanceAndBilling | electricityUnitsUsed, feeAmountPaid, wardenMonthlyPay | generateElectricityBill(), calculateWardenSalary(), printStudentFeeReceipt() | Informational |
| FacilityMaintenance | wifiRouterStatus | repairBrokenWiFiRouter() | Functional |


# 2. High-Cohesion Grouping

Class| Attributes| Operations| Cohesion
StudentManagement| studentName, studentRollNo, roomNumber| assignRoomToStudent(), issueGymMembershipCard()| Informational
MessManagement| breakfastMenu, vegetableStockKg| cookDailyBreakfast(), orderVegetablesFromMarket()| Informational
FinanceAndBilling| electricityUnitsUsed, feeAmountPaid, wardenMonthlyPay| generateElectricityBill(), calculateWardenSalary(), printStudentFeeReceipt()| Informational
FacilityMaintenance| wifiRouterStatus| repairBrokenWiFiRouter()| Functional

                                                                                     

# 3. Before Refactoring

"Before Refactoring" (Diagram A.pdf)

The original design contains all attributes and operations inside one large HostelSuperSystem class.

# 4. After Refactoring

"After Refactoring" (Diagram B .pdf)

The system is divided into smaller classes according to their responsibilities. This improves cohesion and makes the system easier to maintain and modify.


# 5. Sequential Cohesion Workflow

"Sequential Activity Diagram" (Activity-Diagram.png)

The workflow demonstrates sequential cohesion because the output of each activity becomes the input required by the next activity.


# 6. Reflection

This lab helped me understand why a large class containing unrelated responsibilities creates maintenance problems. Refactoring the HostelSuperSystem into smaller classes makes each class more focused and easier to understand. I also learned how cohesion helps in evaluating software design quality. The sequential workflow showed me how the output of one operation can directly become the input of another operation. Overall, high-cohesion design makes software easier to maintain, modify, and understand.
