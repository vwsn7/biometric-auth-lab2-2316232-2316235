# Lab 2 - Face System
Name: Wasan Bader - Saja Bader
Student ID: 2316232 - 2316235
 
## Quiz answers
Q1: B  Q2: C  Q3: D  Q4: B
Q5: A  Q6: D  Q7: B  Q8: C
Q9: D  Q10: C  Q11: B  Q12: D
Q13: C  Q14: C  Q15: B  Q16: D
 
## My results
Genuine average score: 0.77
Impostor average score: -0.03
EER: 4.7% at threshold 0.48
Rank-1 accuracy: 90.0%
My threshold for a phone: 0.40 (FMR 10.0% FNMR 3.0%)
My threshold for a bank vault: 0.70% (FMR 0% FNMR 20.0%)
 
## Reflection (2 sentences each)
1. What was the most difficult step and how did you solve it? Choosing a threshold for the phone unlock to balance between FMR and FNMR.
2. Why is identification (1:N) harder than verification (1:1)? Because identification compares the new template with every stored template in the database, verification compare the template with one template.
3. Where could a face system like this be used, and what could go wrong (privacy, bias, wrong matches)? Used in bank systems, unlocking phones and border security. It could go wrong through privacy leaks, demographic bias causing higher error rate for certain groups, or false matches/rejections especially in large databases. Large databases could be more vulnerable to false rejections and false acceptance.
