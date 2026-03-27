# Practica Polimorfismo

## Ejercicio: Batalla Pokemon - Polimorfismo y Double Dispatch

### Contexto

Se quiere modelar un sistema simplificado de combate Pokemon usando los tres iniciales clasicos:

- **Charmander** (tipo Fuego) - 100 puntos de vida, 30 de ataque
- **Squirtle** (tipo Agua) - 100 puntos de vida, 25 de ataque
- **Bulbasaur** (tipo Planta) - 100 puntos de vida, 28 de ataque

### Reglas de danio

Cuando un Pokemon ataca a otro, el danio base es el valor de ataque del agresor. Sin embargo, el danio efectivo depende de la relacion de tipos entre ambos:

| Atacante \ Defensor | Fuego | Agua | Planta |
|----------------------|-------|------|--------|
| **Fuego**            | x1    | x0.5 | x2     |
| **Agua**             | x2    | x1   | x0.5   |
| **Planta**           | x0.5  | x2   | x1     |

- **Mismo tipo**: el dañio se aplica tal cual (x1).
- **Tipo resistente**: el defensor recibe la mitad del danio (x0.5).
- **Tipo debil**: el defensor recibe el doble de danio (x2).

### Requerimientos

1. Modelar los Pokemon usando **polimorfismo**. Cada Pokemon debe entender el mensaje `atacar(otroPokemon)`.

2. Resolver el calculo de danio mediante **double dispatch**: cuando un Pokemon ataca a otro, el defensor debe determinar cuanto danio recibe segun el tipo del atacante, **sin usar** `if`, `instanceof`, `switch`, ni ninguna forma de pregunta explicita por el tipo.

3. Cada Pokemon debe poder informar su vida actual y si fue derrotado (vida <= 0).

### Ejemplo de uso

```
charmander = new Charmander()
bulbasaur = new Bulbasaur()

charmander.atacar(bulbasaur)    // Fuego vs Planta -> 30 * 2 = 60 de danio
bulbasaur.vidaActual()          // 40

bulbasaur.atacar(charmander)    // Planta vs Fuego -> 28 * 0.5 = 14 de danio
charmander.vidaActual()         // 86
```

### Bonus

- Agregar a **Pikachu** (tipo Electrico, 90 de vida, 27 de ataque). Electrico es fuerte contra Agua (x2), debil contra Planta (x0.5), y neutral contra Fuego (x1). Pensar: que hay que modificar para agregar un nuevo tipo?
- Implementar un metodo `pelear(otroPokemon)` que simule una batalla por turnos hasta que uno de los dos sea derrotado, alternando ataques.