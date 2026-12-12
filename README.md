# GamerQuest

Agente pessoal de IA para organizar o backlog de jogos, acompanhar o progresso e decidir o que jogar depois.

> Projeto desenvolvido para a disciplina **Tópicos Especiais em Programação - IA** — IFPI.

---

## Proposta

Quem joga vários jogos ao mesmo tempo costuma perder o fio da meada: quais estão em andamento, em que ponto parou, o que pretende jogar depois, quais troféus faltam e quanto tempo tem disponível na semana.

O **GamerQuest** resolve isso por meio de uma conversa simples. O agente mantém uma lista organizada dos jogos que você está jogando e dos que pretende jogar, registra seu progresso e usa esses dados para recomendar o próximo jogo ou orientar uma platina.

Em vez de inventar informações, o agente pergunta quando falta um dado importante, como duração, gênero ou plataforma.

## O que o agente faz

### Lista de jogos

O usuário pode adicionar, atualizar e consultar jogos a qualquer momento. Cada jogo tem:

- título;
- status;
- progresso;
- plataforma;
- duração estimada;
- gênero;
- data da última atualização;
- observações, como o local em que parou.

Os status usados são:

| Status | Significado |
|---|---|
| **Fila** | Jogo que o usuário pretende jogar, mas ainda não começou. |
| **Jogando** | Jogo em andamento. |
| **Paralizado** | Jogo pausado, com progresso preservado. |
| **Concluído** | História principal finalizada, sem busca ativa por platina. |
| **Platinando** | História finalizada e troféus/conquistas ainda em andamento. |
| **Platinado** | Jogo com 100% dos troféus/conquistas. |

### Progresso

O agente registra o percentual concluído e detalhes úteis, como:

- “Tomb Raider (2013) — Jogando — 71% — Praia do Naufrágio”;
- “Sea of Stars — Paralizado — ~45% — Pântano Cantamelo”;
- “Danganronpa — Platinando — ~100% — iniciando School Mode”.

Também é possível guardar a plataforma, a duração estimada e o gênero para melhorar as recomendações.

### Recomendação do próximo jogo

Quando o usuário pergunta o que jogar, o agente segue uma ordem clara:

1. **Respeita uma escolha explícita** do usuário.
2. **Prioriza jogos em andamento** (`Jogando`). Se houver mais de um, prefere o de maior progresso e, em empate, o atualizado mais recentemente.
3. **Não ignora jogos parados** (`Paralizado`): pergunta se o usuário quer retomá-los ou escolher algo da fila.
4. **Aplica rotação de ritmo** ao escolher da fila: se o último jogo finalizado foi longo/denso (por exemplo, RPG de 30h+), sugere um jogo curto/linear; caso contrário, mantém a ordem da fila ou a prioridade indicada pelo usuário.
5. **Explica quais dados e preferências influenciaram** a recomendação.
6. **Pergunta quando falta informação** em vez de supor duração, gênero ou progresso.

### Dicas e platina

O agente pode orientar sobre troféus, conquistas, modos extras e requisitos de platina. As dicas e conquistas obtidas são registradas em um histórico para consulta futura.

Quando não souber um detalhe específico de um troféu ou de um jogo, o agente deve dizer que não sabe e pedir mais contexto, em vez de inventar.

### Preferências

O usuário pode informar preferências como:

- horas disponíveis por semana;
- gêneros favoritos;
- plataformas que possui;
- preferência por alternar jogos longos e curtos;
- jogos ou gêneros que quer evitar.

Essas preferências são consideradas nas recomendações.

## Como o agente guarda os dados

O GamerQuest usa o **FileSystem do Agno** com um banco **SQLite** local. Para o usuário, existem três arquivos lógicos:

- `backlog.md` — lista de jogos e progresso;
- `preferencias.md` — preferências declaradas;
- `historico_dicas.md` — dicas, troféus e conquistas.

Esses arquivos ficam dentro de `data/gamer_quest.db`, em um espaço separado por usuário. Nada é gravado no repositório do GitHub.

## Como executar

### Pré-requisitos

- **Python 3.14+** (versão configurada no `pyproject.toml`);
- **uv** (recomendado) ou `pip`;
- uma chave de API do **OpenRouter**.

### 1. Obtenha o projeto

Baixe o repositório ou clone com:

```bash
git clone https://github.com/franciscojillzap/agente-GAMER_QUEST.git
cd gamer_quest-agent
```

### 2. Configure a chave da API

Crie um arquivo `.env` na raiz do projeto:

```dotenv
OPENROUTER_API_KEY=sua-chave-do-openrouter
```

Use o `.env.example` como referência.

> **Nunca envie o `.env` para o GitHub.** Ele já está listado no `.gitignore`.

### 3. Instale as dependências e execute

Com `uv`:

```bash
uv run gamer_quest_agent.py
```

Ou com ambiente virtual e `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -e .
python gamer_quest_agent.py
```

No Linux/macOS, a ativação do ambiente virtual é:

```bash
source .venv/bin/activate
```

### 4. Acesse

O AgentOS sobe por padrão em:

```text
http://localhost:7777
```

## Segurança e privacidade

- O arquivo `.env` contém a chave da API e **não deve ser versionado**.
- O `.gitignore` já ignora `.env`, `.env.*` (exceto `.env.example`) e a pasta `data/`.
- O banco local `data/gamer_quest.db` também não vai para o GitHub.
- Se a chave for exposta acidentalmente, revogue-a no OpenRouter e gere outra.
- Se o `.env` já tiver sido adicionado ao Git antes do `.gitignore`, remova-o do índice com:

```bash
git rm --cached .env
```

Para conferir se o arquivo está sendo ignorado:

```bash
git check-ignore -v .env
```

O agente envia à OpenRouter apenas o conteúdo necessário da conversa para gerar as respostas. Os dados de backlog ficam no banco local.

## Exemplos de uso

- “Adicione Hollow Knight e Celeste à minha fila.”
- “Estou jogando Tomb Raider, 71%, cheguei à Praia do Naufrágio.”
- “Marque Sea of Stars como paralizado, cerca de 45%.”
- “Qual jogo devo jogar agora?”
- “Quero platinar Danganronpa. Quais troféus devo buscar no School Mode?”
- “Salve que tenho 6 horas por semana e prefiro alternar jogos longos e curtos.”
- “Quais jogos ainda estão na minha lista?”
- “Atualize o progresso de Hollow Knight para 35%.”

## Estrutura do projeto

```text
gamer_quest-agent/
├── gamer_quest_agent.py   # configuração do agente e do servidor AgentOS
├── pyproject.toml         # dependências e metadados do projeto
├── .env.example           # modelo de configuração da chave
├── .gitignore             # arquivos que não devem ir para o Git
├── README.md
└── data/                  # criado em tempo de execução (ignorado pelo Git)
    └── gamer_quest.db
```

## Tecnologias

- Python
- Agno (Agent, FileSystem, SqliteDb e AgentOS)
- OpenRouter
- SQLite
- python-dotenv

## Limitações

- O modelo gratuito do OpenRouter pode ter limites de uso, fila ou indisponibilidade temporária.
- O agente não consulta automaticamente bancos externos de jogos; ele trabalha com as informações fornecidas pelo usuário e com o conhecimento do modelo.
- Os dados ficam no computador onde o agente é executado.

## Melhorias futuras

- Integração com APIs de jogos para obter duração, gênero e troféus automaticamente.
- Exportação e importação do backlog em JSON ou Markdown.
- Painel visual para consultar a lista sem abrir o chat.
- Lembretes para retomar jogos parados.
- Suporte a múltiplos usuários com autenticação.

## Autores

Desenvolvido por **Francisco José** e **Lucas Ernandes** para a disciplina **Tópicos Especiais em Programação - IA** — IFPI.
