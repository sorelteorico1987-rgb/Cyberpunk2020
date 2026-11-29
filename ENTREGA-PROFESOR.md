# Documentación técnica

## Objetivo
Implementar un juego de rol narrativo en C# que integre decisiones, resolución de acciones mediante dados, combate y persistencia.

## Diseño orientado a objetos
- **Abstracción:** Personaje, Jugador, Enemigo y Objeto definen contratos comunes.
- **Encapsulación:** propiedades con setters restringidos y colecciones privadas protegen el estado.
- **Herencia:** los roles y enemigos concretos especializan sus respectivas clases base.
- **Polimorfismo:** UsarEspecial() y Atacar() implementan comportamientos específicos; Resolver() admite sobrecargas.

## Validación y persistencia
EntradaConsola valida opciones y alias. GuardadoPartida comprueba los datos JSON antes de reconstruir el estado.

## Diagramas
- [Personajes](Diagramas/UML-Personajes.dot)
- [Motores y servicios](Diagramas/UML-Motores.dot)

## Verificación
Compilación y arranque confirmados en Windows. Resultado de autopruebas: 15 correctas y 0 fallidas. Consultar el [plan de pruebas](PLAN-DE-PRUEBAS.md) para el alcance de la validación.
