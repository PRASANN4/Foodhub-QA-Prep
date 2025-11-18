# Foodhub-QA-Prep 🍔 
*Comprehensive QA Portfolio: Manual & Automation Strategy*

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-FF7F00?style=for-the-badge&logo=testng&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## 📌 Project Overview
This repository serves as a Proof of Concept (PoC) for a robust Quality Assurance framework designed for **Foodhub**, a food delivery application. It demonstrates the ability to translate business requirements into testable scenarios, execute manual validation, and implement scalable test automation.

## 📂 Repository Structure
| **`/Manual_Test_Cases`** | Contains detailed Test Suites (CSV/Markdown) and Sample Bug Reports. |
| **`/Automation_Framework`** | A hybrid framework using **Page Object Model (POM)** design pattern. |
| **`src/main/java/pages`** | Page Classes (Locators & Actions). |
| **`src/test/java/tests`** | Test Scripts (Logic & Assertions). |

## 🧪 Test Coverage
The QA strategy covers the critical **Order Fulfillment Lifecycle**, with sample test cases and automation scripts demonstrating coverage for:
1.  **User Authentication** (Valid/Invalid Login scenarios)
2.  **Restaurant Search** (Filtering by cuisine, rating)
3.  **Cart Management** (Adding/Removing items, quantity updates)
4.  **Checkout Process** (Address validation, Payment gateway simulation)

## 🛠️ Technology Stack
* **Language:** Java 17
* **Web Automation:** Selenium WebDriver 4.x
* **Test Runner:** TestNG
* **Build Tool:** Maven

## 🚀 Automation Sample
The sample Java code (`LoginPage.java` and `LoginTest.java`) strictly follows the **Page Object Model (POM)** to ensure:
* **Readability:** Tests are easy to understand.
* **Maintainability:** Locators are centralized in Page Classes.
* **Reusability:** Actions can be called across multiple test flows.

## 🐛 Defect Reporting
Sample bug reports are included in the `Manual_Test_Cases` folder, demonstrating adherence to standard reporting protocols (Summary, Steps to Reproduce, Expected vs. Actual Result, Severity).

---
*Created by Prasanna A - Aspiring QA Engineer*
