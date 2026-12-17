# Arquitectura de la IA

Cómo se organiza el código cuando el proyecto esté completo. Los nombres siguen el [glosario del backend](https://github.com/sotacaballorey/sotacaballorey-backend/blob/main/docs/architecture.md#glosario).

## Carpetas

```
├── .github/workflows/    # ci, release y audit
├── Cargo.toml
├── Cargo.lock
├── rust-toolchain.toml
├── Dockerfile
├── .env.example
├── src/
│   ├── lib.rs
│   ├── bot.rs
│   ├── bots/
│   │   ├── random.rs
│   │   ├── rules.rs
│   │   └── monte_carlo.rs    # desde F6
│   ├── simulation.rs
│   ├── api.rs
│   └── bin/
│       ├── server.rs
│       └── simulator.rs
├── tests/
│   └── api.rs
└── benches/
    └── decision.rs           # desde F6
```

## Qué contiene cada archivo

| Archivo | Contiene |
|---|---|
| `bot.rs` | `trait Bot` |
| `bots/random.rs` | `RandomBot` |
| `bots/rules.rs` | `RuleBot`, con una función por regla: abrir, responder, igualar |
| `bots/monte_carlo.rs` | `MonteCarloBot` |
| `simulation.rs` | Jugar una partida entre cuatro bots |
| `api.rs` | Rutas `/health`, `/move` y `/exchange` |
| `bin/server.rs` | Lee la configuración y arranca el servicio |
| `bin/simulator.rs` | Enfrenta a los bots y muestra los resultados |

```rust
pub trait Bot {
    fn choose_move(&mut self, view: &PlayerView) -> Move;
    fn choose_exchange(&mut self, view: &PlayerView, count: usize) -> Vec<Card>;
}
```

## Límites

- Los bots no conocen Axum: reciben una `PlayerView` y devuelven su decisión.
- `api.rs` traduce entre HTTP y los bots, sin lógica de juego.
- Las reglas vienen siempre de `game`. Si falta algo, se añade allí y se publica un tag.
