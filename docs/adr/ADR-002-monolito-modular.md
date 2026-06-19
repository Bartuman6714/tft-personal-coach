# ADR-002 - Monolito modular frente a microservicios

## Estado
Aceptado

## Contexto
El proyecto TFT Personal Coach nace como una aplicación personal para analizar partidas de Teamfight Tactics y ofrecer recomendaciones al jugador.

Actualmente solo existe un desarrollador, un usuario principal y una necesidad clara de iterar rápido.

En el futuro podría abrirse a más jugadores, integrarse con Riot API, analizar vídeos de partidas o incorporar módulos de IA más avanzados.

## Decisión
Se utilizará un monolito modular basado en Spring Boot.

El sistema se organizará internamente por módulos funcionales, manteniendo una única aplicación desplegable.

Módulos iniciales previstos:

- coach
- gamestate
- matchhistory
- riot
- userprofile
- shared

## Consecuencias

### Ventajas
- Menor complejidad inicial.
- Desarrollo más rápido.
- Despliegue sencillo.
- Menor coste operativo.
- Más fácil de depurar.
- Permite separar dominios sin crear microservicios prematuros.

### Inconvenientes
- Si el producto crece mucho, algunos módulos podrían necesitar separarse.
- Requiere disciplina para no convertirlo en un “big ball of mud”.

## Evolución futura
Si el producto crece, se podrán extraer módulos concretos como servicios independientes:

- riot-ingestion-service
- video-analysis-service
- recommendation-engine-service