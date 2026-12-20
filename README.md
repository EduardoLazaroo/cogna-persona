# NPCVerse — NPCs com memória vetorial e estado emocional

![NPCVerse — NPCs com memória vetorial e estado emocional](docs/thumbnail.webp)

Aplicação web para criar NPCs (personagens não jogáveis) e conversar com eles. Cada personagem lembra das conversas anteriores, por meio de memória vetorial no Qdrant e histórico no MySQL, e muda de emoção e humor ao longo do diálogo.

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Qdrant](https://img.shields.io/badge/Qdrant-memória_vetorial-DC244C)](https://qdrant.tech/)
[![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![License](https://img.shields.io/badge/Licença-MIT-green)](LICENSE)

> Contexto: projeto de estudo em IA aplicada a jogos e narrativas interativas, desenvolvido entre junho e agosto de 2025 (repositório `cogna-persona`, aplicação NPCVerse).

## Sobre

NPCs de jogos costumam responder com falas fixas e esquecem o que o jogador disse. O NPCVerse testa uma abordagem com geração aumentada por recuperação (RAG): a cada mensagem, o sistema recupera o que é relevante na memória daquele personagem e monta um prompt com a ficha dele, o estado emocional atual, as últimas interações e as memórias mais parecidas com a mensagem recebida.

As falas são vetorizadas localmente com SentenceTransformers (`all-MiniLM-L6-v2`, 384 dimensões) e guardadas no Qdrant com o `npc_id` no payload, de forma que a busca só considera memórias daquele personagem (score mínimo de 0,3). O MySQL guarda a ficha (`npcs`), o histórico de interações (`interactions`) e a narrativa (`story_log`). O `gpt-4o-mini` gera a resposta, classifica a emoção da mensagem do usuário e define o novo humor e a nova emoção do NPC.

## Funcionalidades

- Cadastro manual de NPCs: mundo de origem, arquétipo, alinhamento, traços, voz, habilidades, bordão, história e tags.
- Geração de NPC a partir de um termo de busca (ex.: "ferreiro anão"), com ficha completa em JSON gerada pela OpenAI e avatar do RoboHash.
- Conversa com o NPC selecionado, com memória de longo prazo (Qdrant) e de curto prazo (últimas interações no MySQL).
- Atualização persistente de emoção e humor do personagem após cada resposta.
- Histórico da narrativa por NPC.
- Script `clear_qdrant.py` para limpar e recriar a coleção de memória.

## Demonstração

![Tela principal com um NPC selecionado](docs/screenshots/01-npc-selecionado.png)

> Captura feita localmente com MySQL e Qdrant em Docker e um NPC de teste cadastrado pela própria API, sem chave da OpenAI (por isso o histórico está vazio).

Diagramas da arquitetura e do fluxo de memória:

![Arquitetura do NPCVerse](evidencias/arquitetura_npc_verse.png)

![Fluxo de memória e modulação emocional](evidencias/fluxo_emocional_memoria_npc.png)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Python, Flask 3.1, Flask-CORS |
| Front-end | HTML (Jinja2), CSS e JavaScript puro |
| Memória vetorial | Qdrant + SentenceTransformers (`all-MiniLM-L6-v2`) |
| Banco relacional | MySQL 8 (`mysql-connector-python`) |
| Geração de texto | OpenAI `gpt-4o-mini` |

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Interface web |
| `GET` | `/npcs` | Lista os NPCs cadastrados |
| `GET` | `/npc/<nome>` | Ficha de um NPC |
| `POST` | `/register_npc` | Cadastra um NPC (JSON com os campos da ficha) |
| `POST` | `/search_npc` | Gera um NPC a partir de `{"query": "..."}` (OpenAI) |
| `POST` | `/interact_npc` | Envia `{"from", "to", "message"}` e recebe a resposta do NPC |
| `GET` | `/story_log?npc_name=<nome>` | Histórico da narrativa do NPC |

## Estrutura do projeto

```text
cogna-persona/
├── app.py                     # Criação do app Flask e rotas / e /npcs
├── routes/npcverse_routes.py  # Rotas de NPC, interação, histórico e geração
├── services/
│   ├── interaction_service.py # Montagem do contexto (RAG), chamada à LLM e emoções
│   ├── qdrant_service.py      # Coleção npc_memory, inserção e busca filtrada
│   └── embedding_service.py   # SentenceTransformers
├── models/
│   ├── db.py                  # Conexão MySQL via variáveis de ambiente
│   ├── npcverse_model.py      # Consultas SQL
│   └── sql.sql                # Criação do banco e das tabelas
├── templates/index.html
├── static/                    # main.js e style.css
├── clear_qdrant.py
└── evidencias/                # Diagramas e log de validação
```

## Como executar

### Pré-requisitos

- Python 3.10+ (testado com 3.12)
- MySQL 8 e Qdrant. Com Docker:

```bash
docker run -d --name npcverse-mysql -e MYSQL_ROOT_PASSWORD=<senha> -p 3306:3306 mysql:8.0
docker run -d --name npcverse-qdrant -p 6333:6333 qdrant/qdrant
```

- Chave da OpenAI para gerar NPCs e conversar (sem ela, a interface e o cadastro manual funcionam, mas as respostas não são geradas).

### Instalação

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # inclui PyTorch (download grande)
cp .env.example .env               # preencha as variáveis
mysql -h 127.0.0.1 -u root -p < models/sql.sql
python app.py                      # http://127.0.0.1:5000
```

Na primeira execução, o modelo `all-MiniLM-L6-v2` (~90 MB) é baixado do Hugging Face.

### Variáveis de ambiente

Veja [`.env.example`](.env.example): `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_NAME`, `QDRANT_URL`, `QDRANT_API_KEY` e `OPENAI_API_KEY`.

## Validação

- Nesta revisão: dependências instaladas em Python 3.12, MySQL 8 e Qdrant em Docker, `models/sql.sql` aplicado, app em execução com `GET /`, `GET /npcs` e `POST /register_npc` funcionando. As rotas que usam a OpenAI não foram chamadas.
- O arquivo [`evidencias/log_execucao_real.txt`](evidencias/log_execucao_real.txt) registra um teste anterior com 3 NPCs de exemplo e consultas semânticas no Qdrant (scores entre 0,55 e 0,56 para as melhores correspondências).

Materiais de apresentação: [`APRESENTACAO.md`](APRESENTACAO.md) e [`NPC_Verse_Relatorio_Publicacao.docx`](NPC_Verse_Relatorio_Publicacao.docx).

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
