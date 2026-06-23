# Fase 4 — imagem do serviço de inferência Rust
# Build multi-stage: compila em rust:slim, roda em debian:slim

FROM rust:1.79-slim AS builder
WORKDIR /app
# COPY e RUN cargo build --release virão aqui

FROM debian:bookworm-slim
WORKDIR /app
# COPY --from=builder e ENTRYPOINT virão aqui
