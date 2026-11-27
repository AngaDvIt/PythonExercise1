# Exempel på lösningar - det kan finnas flera sätt att lösa de olika övningarna på , det viktiga är dom fungerar som tänkt 

### Exercise_one
```
print("Hello World!")
```

### Exercise_two

```
name = input("Skriv ditt namn: ")

print("Hej ", name)

# Alternativt

name = input("Skriv ditt namn: ")

print(f"Hej {name}")

```

### Exercise_three

```

print("Addition " ,53 + 89)
print("Division " ,53 / 89)
print("Division - heltal" ,53 // 89)
print("Subtraktion", 53 - 89)
print("Multiplikation" ,53 * 89)
print("Upphöjt till " ,53 ** 89)
print("Modulus - rest av division " ,53 % 89)

```
### Exercise_four

```

tal1 = "42"
tal2 = 19.8
tal3 = 25

tal1 = int(tal1)
tal2 = int(tal2)
tal2 = str(tal3)

print(tal1)
print(tal2)
print(tal3)

print(type(tal1))
print(type(tal2))
print(type(tal3))

```

### Exercise_five

```

tal = 4.78654
pris = 19.876

print(round(tal))
print(round(pris, 1 ))


```
### Exercise_six

```

tal1 = 53
tal2 = 54

print(tal1 == tal2)
print(tal1 != tal2)

```

### Exercise_seven

```

x = 15

print(x > 10 and x < 20)


```
### Exercise_eight

```

age = int(input("Hur gammal är du ?"))

if age >= 18:
    print("Du får ta körkort")
else:
    print("Du är för ung för att ta körkort")


```
### Exercise_nine

```
lösenord = "python123"

if lösenord == "python123":
    print("Rätt lösenord!")
else:
    print("Fel lösenord!")
```

### Exercise_ten

```
temperatur = int(input("Ange temperaturen"))

if  temperatur > 25:
    print("Det är varmt ute!")
elif temperatur == 25:
    print("Det är lagom varmt!")
elif temperatur < 25:
    print("Det är ganska kallt!")

```

### Exercise_eleven

```
raknare = 10

while raknare >= 1:

    print(raknare)
    
    raknare = raknare - 1

```

### Exercise_twelve

```

health_points = 100

while health_points > 0:
    print("Player healtpoints: " , health_points)
    health_points = health_points - 20
print("Game Over!")

```
