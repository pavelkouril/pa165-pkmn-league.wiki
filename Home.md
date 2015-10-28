# Zadání projektu

K získání přístupu do pokémonové ligy musejí nejprve trenéři získat určitý počet odznaků ze stadionů. Odznak lze získat poražením vůdce stadionu, který je také trenérem. Aplikace bude sloužit k evidenci jednotlivých trenérů, odznaků které získali, stadionů a pokémonů náležících trenérům. Každý pokémon bude mít jméno, přezdívku, typ, úroveň a příslušnost ke konkrétnímu trenérovi. Každý stadion bude mít město ve kterém leží, typové zaměření a trenéra který je vůdcem stadionu. Odznak bude obsahovat stadion původu a trenéra, který jej získal. U jednotlivých trenérů pak bude uchováno jméno, příjmení a datum narození. Pokud je vůdce trenérem daného stadionu nesmí získat jeho odznak.

# 1st Milestone Project Requirements PA165 
**1st milestone project done: Fri 30.10. 23:59**

- create a project in a Github repository that is publicly accessible (for read) choose a short and descriptive name. Create some project wiki to publish other information for your project.

- on the project wiki there will be a project description, a use case diagram and a class diagram for entity classes. There will be at least two user roles in the use case diagram. Associations between entities will be present in the class diagram.  

- create 4 entity classes for your project.

- create a DAO layer interface (with proper javadoc).

- create the JPA implementation of the DAO classes (CRUD operations are enough for the first checkpoint).

- create unit tests for DAO classes (use in-memory database).

- every team member should work with different entities on different parts of the project (e.g. member 1 will create implementation of DAO for entity A, but member 2 will create unit test for entity A). In every class there will  be javadoc @author with the name of the class author. Also you must commit into Git only the changes that you made yourself. If you commit on behalf of somebody else this will not be regarded as his work!

- the project will be built using maven, and make sure you have all dependencies correctly configured, so it is possible to build it using just the command line.

# Entity

## Badge

> Odznak lze získat poražením vůdce stadionu, který je také trenérem. Odznak bude obsahovat *stadion původu* a *trenéra, který jej získal*. Pokud je vůdce trenérem daného stadionu nesmí získat jeho odznak. 

- ID: int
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

- ID: int
- speciesId: int
- speciesName: string
- nickname: string (nullable)
- primaryType: PokemonType
- secondaryType: PokemonType
- level: int (1-100)
- trainer: Trainer

## Gym

> Každý stadion bude mít **město** ve kterém leží, **typové zaměření** a *trenéra, který je vůdcem stadionu*. 

- ID: int
- city: string
- type: string
- leader: Trainer