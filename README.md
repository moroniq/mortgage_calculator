\# Mortgage Calculator 🏦 / Kalkulator hipoteczny 🏦



This Python script calculates the monthly installment of a fixed-term mortgage based on:

\- `stopa` – annual base interest rate

\- `marża` – bank's margin

\- `kredyt` – loan amount

\- `długość` – repayment period in years



It uses the standard annuity formula to determine equal monthly payments over the loan term.



Ten skrypt w Pythonie oblicza miesięczną ratę kredytu hipotecznego o stałym okresie spłaty na podstawie:

\- `stopa` – roczna stopa bazowa

\- `marża` – marża banku

\- `kredyt` – kwota kredytu

\- `długość` – okres spłaty w latach



Do obliczeń wykorzystuje standardowy wzór annuitetowy (równe raty przez cały okres spłaty).



---



\## 📌 How it works / Jak to działa



1\. The user provides / Użytkownik podaje:

&nbsp;  - base interest rate (np. `0.01` = 1%)

&nbsp;  - bank's margin (np. `0.015` = 1,5%)

&nbsp;  - loan amount (minimum 10 000 PLN)

&nbsp;  - repayment period in years (minimum 5 years)

2\. The program calculates / Program oblicza:

&nbsp;  - total annual interest rate / całkowitą roczną stopę procentową

&nbsp;  - monthly interest rate / miesięczną stopę procentową

&nbsp;  - number of installments / liczbę rat

&nbsp;  - fixed monthly installment amount / wysokość równej raty miesięcznej

3\. Displays the result with two decimal places / Wyświetla wynik z dokładnością do dwóch miejsc po przecinku.



---



\## 💬 Example interaction / Przykład działania



Podaj stopę kredytową w formacie 0.01, gdzie 0.01 = 1%: 0.01

Podaj marżę banku w formacie 0.01, gdzie 0.01 = 1%: 0.015

Podaj kwotę kredytu: 300000

Podaj liczbę lat spłaty kredytu: 25

Rata kredytu wyniesie: 1409.41 zł



---



\## 🛠 Technologies used / Technologie



\- Python 3  

\- `try`/`except` for input validation / do walidacji danych wejściowych  

\- Mathematical operations for annuity calculation / operacje matematyczne do obliczenia rat annuitetowych  

\- Conditional checks for realistic loan parameters / warunki sprawdzające realistyczne parametry kredytu  



---



\## 🧠 What this project demonstrates / Co pokazuje ten projekt



\- Handling user input / obsługa danych wprowadzanych przez użytkownika  

\- Calculations based on financial formulas / obliczenia oparte na wzorach finansowych  

\- Basic input validation / podstawowa walidacja danych wejściowych  

\- Clear, formatted result presentation / czytelna i sformatowana prezentacja wyniku  



---



Created with 💡 by Olga



