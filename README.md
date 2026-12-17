# Sotacaballorey · IA

Los bots de **Sotacaballorey**, una web para jugar al culo (o presidente) con baraja española. Es un servicio interno: recibe lo que ve un jugador y devuelve qué jugada haría.

> 🚧 **En desarrollo.** Este README describe cómo será el proyecto terminado. El avance está en el [`todo.md` del backend](https://github.com/sotacaballorey/sotacaballorey-backend/blob/main/todo.md).

## Los tres repos

| Repo | Qué hace |
|---|---|
| [sotacaballorey-backend](https://github.com/sotacaballorey/sotacaballorey-backend) | Reglas del juego, API, WebSocket y base de datos |
| **sotacaballorey-ia** (este) | Servicio interno que decide las jugadas de los bots |
| [sotacaballorey-frontend](https://github.com/sotacaballorey/sotacaballorey-frontend) | La web, en SvelteKit |

## Los bots

| Nivel | Bot | Cómo juega |
|---|---|---|
| Fácil | `RandomBot` | Cualquier jugada válida, al azar |
| Medio | `RuleBot` | Echa lo mínimo, guarda doses y ases, y salta turnos cuando conviene |
| Difícil | `MonteCarloBot` | Simula muchos repartos posibles y elige la jugada con mejor resultado medio |

**Los bots no hacen trampas.** Solo reciben una `PlayerView`, la misma información que tendría una persona en su sitio.

## Empezar

Necesitas [Rust](https://rustup.rs).

```bash
git clone https://github.com/sotacaballorey/sotacaballorey-ia
cd sotacaballorey-ia
cp .env.example .env
cargo run --bin server
```

Comprueba que responde:

```bash
curl localhost:3001/health
```

| Variable | Para qué sirve | Ejemplo |
|---|---|---|
| `PORT` | Puerto del servicio | `3001` |
| `RUST_LOG` | Nivel de detalle de los logs | `info` |

## API

| Ruta | Recibe | Devuelve |
|---|---|---|
| `GET /health` | Nada | 200 si está en marcha |
| `POST /move` | `PlayerView` y, desde F6, el nivel | Una `Move` |
| `POST /exchange` | `PlayerView`, cuántas cartas dar y, desde F6, el nivel | Las cartas elegidas |

El servicio no guarda nada entre peticiones y **no debe ser accesible desde internet**: solo lo llama el backend. Si no responde a tiempo, el backend hace una jugada válida al azar.

## Comandos

| Comando | Qué hace |
|---|---|
| `cargo test` | Ejecuta los tests |
| `cargo fmt` | Da formato al código |
| `cargo clippy -- -D warnings` | Busca errores habituales |
| `cargo run --release --bin simulator -- 1000` | Enfrenta a los bots en 1.000 partidas |
| `cargo bench` | Mide la velocidad (desde F6) |

## Estructura

El detalle de cada archivo está en [`docs/architecture.md`](docs/architecture.md).

## Trabajar con las reglas

Las reglas vienen del crate `game` del backend, fijado a un tag en `Cargo.toml`:

```toml
[dependencies]
game = { git = "https://github.com/sotacaballorey/sotacaballorey-backend", tag = "v0.1.0" }
```

Para probar cambios en `game` sin publicar una versión, clona los dos repos en la misma carpeta y crea `.cargo/config.toml` en este:

```toml
[patch."https://github.com/sotacaballorey/sotacaballorey-backend"]
game = { path = "../sotacaballorey-backend/crates/game" }
```

Ese archivo es solo para tu ordenador y debe estar en `.gitignore`. La dirección tiene que ser idéntica a la de `Cargo.toml`.

Antes de subir cambios, quítalo un momento y ejecuta `cargo test`: así compruebas que todo funciona con la versión publicada. Mientras esté activo, Cargo también puede modificar `Cargo.lock`; no subas ese cambio.

## Resultados

Puesto medio en 1.000 partidas, rotando los asientos. Menos es mejor.

| Enfrentamiento | Primer bot | Segundo bot |
|---|---|---|
| `RuleBot` contra `RandomBot` | Pendiente | Pendiente |
| `MonteCarloBot` contra `RuleBot` | Pendiente | Pendiente |

## Licencia

[MIT](LICENSE).
