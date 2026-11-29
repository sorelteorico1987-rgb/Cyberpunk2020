# NEON 2020 — Ecos de Night City

Juego de rol narrativo por consola desarrollado en C# con .NET 10 como proyecto académico de Programación II.

## Funcionalidades
- Tres roles jugables: Mercenario, Netrunner y Arreglador.
- Cuatro capítulos con decisiones, pruebas de habilidad y combate por turnos.
- Gestión de inventario, recursos y progreso mediante archivos JSON.
- Tres desenlaces narrativos y final por derrota.
- Validación de entradas y autopruebas.

## Requisitos y ejecución
Se requiere .NET SDK 10. Desde la raíz del repositorio:

```bash
dotnet run
```

## Arquitectura
| Directorio | Responsabilidad |
|---|---|
| Modelo | Entidades, personajes y estado |
| Motores | Narrativa, combate y reglas |
| Servicios | Entrada, dados, persistencia y pruebas |
| Diagramas | Diagramas UML en formato DOT |

## Verificación
```bash
dotnet run -- --autoprueba
```
Resultado observado en Windows: **15 pruebas correctas, 0 fallidas**. La cobertura manual de todas las rutas narrativas queda pendiente de documentar.

## Documentación
- [Descripción técnica](ENTREGA-PROFESOR.md)
- [Plan de pruebas](PLAN-DE-PRUEBAS.md)
- [UML de personajes](Diagramas/UML-Personajes.dot)
- [UML de motores](Diagramas/UML-Motores.dot)

## Créditos
Proyecto académico realizado con asistencia de ChatGPT (OpenAI). Ambientación inspirada en Cyberpunk 2020, de Mike Pondsmith y R. Talsorian Games. Historia original y reglas adaptadas con fines educativos; proyecto no oficial.
