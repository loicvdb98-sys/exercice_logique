# Exercice 3 — Expressions logiques

## Objectif
Évaluer une série d'expressions logiques en utilisant les variables A, B, C et D, puis vérifier les résultats avec Python.

---

## Valeurs initiales
- A = 13  
- B = 5  
- C = True  
- D = not(C) = False  

---

## Résultats des expressions

1. (A > 10) and (B < 20) → True  
2. (C != 40) or (D >= 100) → True  
3. (A == 2) and (not (B > 15)) → False  
4. (C > 50) or (not (D < 200)) → False  
5. ((A < B) and (C > 30)) or (D == 270) → False  
6. not ((A * B) > 100) → True  
7. ((B == 15) or ((C > 60) and (A < 5))) → False  
8. (((B == 15) or ((C > 60) and (A < 5))) and (A < B)) or (not (B == 9)) → True  

---

## Code Python

```python
A = 13
B = 5
C = True
D = not C

print((A > 10) and (B < 20))
print((C != 40) or (D >= 100))
print((A == 2) and (not (B > 15)))
print((C > 50) or (not (D < 200)))
print(((A < B) and (C > 30)) or (D == 270))
print(not ((A * B) > 100))
print((B == 15) or ((C > 60) and (A < 5)))
print((((B == 15) or ((C > 60) and (A < 5))) and (A < B)) or (not (B == 9)))
