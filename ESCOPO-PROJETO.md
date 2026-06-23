# Escopo Geral — Serviço de Inferência em Rust com Loop de Drift/Retreino

> Projeto de portfólio voltado para **ML Infra / Platform Engineering**.
> Sinal central: "eu treino o modelo, mas principalmente sei *servir* e *operar* ML em produção — e sei descer ao baixo nível em Rust quando importa."

---

## 1. Visão geral

Um sistema completo de ciclo de vida de ML onde o modelo é **simples de propósito** e o
diferencial está na **engenharia em volta dele**: um serviço de inferência escrito em
Rust, instrumentado, com monitoramento de drift e um pipeline de retreino que fecha o ciclo.

A tese do projeto: a maioria dos juniores de ML entrega notebook. Este projeto entrega
**sistema** — dados sujos entram de um lado, modelo no meio, API servindo, e observabilidade
+ retreino do outro. O modelo ser modesto é intencional; o que impressiona é o ciclo fechado.

---

## 2. O que este projeto prova (sinais de carreira)

- **Rust em ML não é hobby** — sei servir inferência performática fora do conforto do Python.
- **Entendo as entranhas** — carrego pesos, faço forward pass, lido com tensores no baixo nível.
- **Penso em produção** — métricas, drift, retreino, deploy, CI/CD, não só `model.fit()`.
- **Fecho o ciclo** — o sistema se mantém de pé e se atualiza, não é demo de uma rodada só.

Isso é exatamente o cruzamento entre o que já domino (Docker, CI/CD, full-stack, Rust)
e onde quero chegar (ML infra). Não jogo fora o trunfo de saber shippar.

---

## 3. Arquitetura

```
┌─────────────┐   treina/exporta   ┌──────────────────────┐
│  Treino     │ ─────────────────► │  Artefato do modelo  │
│  (Python)   │   safetensors      │  (pesos + metadata)  │
└─────────────┘                    └──────────┬───────────┘
      ▲                                        │ carrega
      │ dispara retreino                       ▼
┌─────┴───────────┐                 ┌──────────────────────┐
│  Pipeline de    │                 │  Serviço de          │
│  retreino       │ ◄────────────── │  inferência (RUST)   │ ◄── requisições
│  (orquestração) │   sinal drift   │  candle + axum       │ ──► predições
└─────────────────┘                 └──────────┬───────────┘
                                                │ loga input+saída+confiança
                                                ▼
                                     ┌──────────────────────┐
                                     │  Monitoramento       │
                                     │  drift + métricas     │
                                     │  (Prometheus/Grafana) │
                                     └──────────────────────┘
```

### Componentes

1. **Treino (Python)** — stack que já domino. Treina um classificador simples e exporta
   pesos em `safetensors` + um JSON de metadata (versão, classes, hashes do dataset).
2. **Serviço de inferência (Rust)** — o coração do portfólio. Carrega os pesos com `candle`,
   faz o forward pass, expõe HTTP via `axum`. Sem Python no caminho quente.
3. **Monitoramento** — o serviço loga cada predição (input resumido, classe, confiança).
   Um job calcula drift (mudança na distribuição de entrada / queda de confiança) e expõe
   métricas em formato Prometheus.
4. **Loop de retreino** — quando o drift cruza um limiar, dispara retreino, gera novo
   artefato versionado, e o serviço recarrega o modelo (hot-reload ou redeploy).
5. **Infra** — tudo containerizado, CI/CD no GitHub Actions, deploy num alvo único.

---

## 4. Decisões técnicas (já tomadas — não reabrir sem motivo)

| Área | Escolha | Por quê |
|---|---|---|
| Framework de inferência Rust | **`candle`** (HuggingFace) | Rust puro, carrega `safetensors`, sinaliza profundidade. Fallback: `ort` (ONNX Runtime) se candle custar tempo demais. |
| Servidor HTTP | **`axum`** | Padrão de fato no ecossistema Tokio, async, limpo. |
| Formato do modelo | **`safetensors`** | Interop Python↔Rust trivial, seguro, sem pickle. |
| Treino | **Python (PyTorch)** | Não reinventar treino em Rust — não é o ponto. O ponto é *servir*. |
| Métricas | **Prometheus** (formato de texto) | Padrão de indústria, fácil de expor de Rust. |
| Dashboard | **Grafana** (ou painel HTML simples no MVP) | Visual vende o projeto em entrevista. |
| Deploy | Container único + Docker Compose | Realista sem virar projeto de DevOps. |

### Domínio do modelo (escolher 1)

- **Opção A — Classificador de texto genérico** (ex.: categoria de notícia / sentimento).
  Dataset limpo, foco 100% na engenharia. *Mais rápido de subir.*
- **Opção B — Classificador de arquivos da migração** (tipo/categoria de documento a partir
  de nome + metadados). Dados reais e sujos do meu trabalho. *Narrativa mais forte:
  "resolvi problema real com dado bagunçado", mas exige preparar o dataset.*

> Recomendação: começar pela **A** para destravar a infra rápido, e migrar pra **B** como
> incremento se sobrar fôlego. A infra é a mesma; só troca o que entra.

---

## 5. Escopo MVP (o que precisa existir pra "contar")

O MVP é **pequeno e completo e deployado**. Projeto pela metade não vale nada no portfólio.

- [ ] Modelo treinado em Python e exportado em `safetensors` + metadata JSON.
- [ ] Serviço Rust que carrega o modelo e responde `POST /predict` com classe + confiança.
- [ ] Endpoint `GET /metrics` expondo contadores básicos (requisições, latência, confiança média).
- [ ] Logging estruturado de cada predição (input + saída + confiança + versão do modelo).
- [ ] Cálculo de drift offline (script que lê os logs e reporta se a distribuição mudou).
- [ ] Dockerfile do serviço + Docker Compose subindo serviço + Prometheus.
- [ ] CI no GitHub Actions: build, test, lint (`clippy`), e build da imagem.
- [ ] README decente: o que é, arquitetura, como rodar, *o que isso demonstra*.

Se isso estiver de pé, deployado, e o README contar a história — **já é um portfólio forte.**
Tudo abaixo é incremento, não requisito.

---

## 6. Incrementos (depois que o MVP estiver vivo)

- Retreino automático disparado por drift (fechar o loop de verdade).
- Hot-reload do modelo sem derrubar o serviço.
- Versionamento de modelo + rollback.
- Dashboard Grafana com painéis de drift e latência.
- Benchmark Rust vs. servir o mesmo modelo em Python (números concretos = ouro em entrevista).
- Migrar para o domínio B (arquivos da migração) com dataset real.
- Batching de requisições no serviço de inferência.

---

## 7. Roadmap por fases

| Fase | Foco | Resultado |
|---|---|---|
| 0 | Setup repo, decidir domínio, baixar/preparar dataset | Repo + dataset pronto |
| 1 | Treinar e exportar modelo (Python) | Artefato `safetensors` funcionando |
| 2 | Serviço Rust: carregar pesos + `/predict` | Inferência respondendo em Rust |
| 3 | Logging + `/metrics` + drift offline | Observabilidade mínima |
| 4 | Docker + Compose + CI + README | **MVP deployável — fim do escopo mínimo** |
| 5+ | Incrementos da seção 6 | Diferenciação extra |

> As fases não têm prazo fixo de propósito — sou estudante com emprego. A regra é:
> **não pular para a fase seguinte sem a anterior fechada.** Largura antes de profundidade.

---

## 8. Definição de "pronto" (Definition of Done)

Um item só está pronto quando:

- Roda num `docker compose up` limpo, do zero, sem passo manual escondido.
- Tem ao menos um teste cobrindo o caminho feliz.
- Passa no `clippy` sem warnings (Rust) e no lint do Python.
- Está documentado no README no nível "outra pessoa consegue rodar".

---

## 9. Riscos e armadilhas de escopo

- **Inchaço de escopo** — o risco #1. Vontade de adicionar autenticação, multi-modelo, UI
  bonita *antes* do MVP fechar. Resistir. Cada incremento é tentação de não terminar.
- **`candle` custar tempo demais** — se carregar o modelo virar pesadelo, cair pro `ort`
  (ONNX Runtime) sem culpa. O sinal "servi em Rust" continua de pé.
- **Treino virar o foco** — fácil cair no buraco de tunar o modelo. Lembrar: o modelo é
  commodity aqui. A engenharia é o produto.
- **Domínio B cedo demais** — preparar dataset sujo é trabalho. Não bloquear a infra com isso.

---

## 10. Métricas de sucesso

**Do projeto:**
- Serviço responde inferência em Rust, deployado, com observabilidade.
- Loop de drift→retreino funcionando ponta a ponta (meta de incremento).

**Do portfólio (a que importa de verdade):**
- README que faz um recrutador de ML infra entender em 2 minutos o que eu sei fazer.
- Capacidade de explicar cada decisão da seção 4 numa entrevista, com trade-offs.
- Bônus matador: número de benchmark Rust vs Python pra citar.
