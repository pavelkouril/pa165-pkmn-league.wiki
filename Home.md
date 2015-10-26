# Zadání projektu

K získání přístupu do pokémonové ligy musejí nejprve trenéři získat určitý počet odznaků ze stadionů. Odznak lze získat poražením vůdce stadionu, který je také trenérem. Aplikace bude sloužit k evidenci jednotlivých trenérů, odznaků které získali, stadionů a pokémonů náležících trenérům. Každý pokémon bude mít jméno, přezdívku, typ, úroveň a příslušnost ke konkrétnímu trenérovi. Každý stadion bude mít město ve kterém leží, typové zaměření a trenéra který je vůdcem stadionu. Odznak bude obsahovat stadion původu a trenéra, který jej získal. U jednotlivých trenérů pak bude uchováno jméno, příjmení a datum narození. Pokud je vůdce trenérem daného stadionu nesmí získat jeho odznak.

# Entity

## Badge

> Odznak lze získat poražením vůdce stadionu, který je také trenérem. Odznak bude obsahovat *stadion původu* a *trenéra, který jej získal*. Pokud je vůdce trenérem daného stadionu nesmí získat jeho odznak. 

- gym: Gym
- trainer: Trainer

## Trainer

> Aplikace bude sloužit k evidenci jednotlivých trenérů, odznaků které získali, stadionů a pokémonů náležících trenérům. U jednotlivých trenérů pak bude uchováno **jméno**, **příjmení** a **datum narození**.

- ID: int
- name: string
- surname: string
- dateOfBirth: Date

## Pokemon

> Každý pokémon bude mít **jméno**, **přezdívku**, **typ**, **úroveň** a *příslušnost ke konkrétnímu trenérovi*.

- ID
- name 
- nickname: string (nullable)
- type: string
- level: int (1-100)
- trainer: Trainer

## Gym

> Každý stadion bude mít **město** ve kterém leží, **typové zaměření** a *trenéra, který je vůdcem stadionu*. 

- city: string
- type: string