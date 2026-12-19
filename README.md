# Desafio-DIO3
GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

# 🛡️ DIO Agent AppSec

> O [DIO Agent](https://github.com/digitalinnovationone/dio-agent) especializado em **análise de vulnerabilidades**: um mentor de cibersegurança que entende o contexto, avalia impacto, probabilidade e severidade e orienta a correção, em vez de responder direto.




---

## 1. A especialização e por que ela existe

Um chat genérico, ao ouvir "meu servidor está exposto, o que faço?", costuma despejar uma lista de comandos. Um profissional de segurança faz o contrário: pergunta antes. Exposto como? Que serviço? Que dados? Só depois avalia o risco e orienta.

Esta especialização ensina o DIO Agent a seguir esse caminho:

1. confirma que o alvo é do estudante ou de laboratório;
2. pergunta o contexto, uma pergunta por vez, antes de sugerir qualquer comando;
3. localiza e nomeia a falha (CWE, OWASP);
4. explica como ela funciona e cita a técnica do **MITRE ATT&CK**;
5. avalia **impacto, probabilidade e severidade**;
6. orienta a correção por uma escada de dicas;
7. valida com uma nova varredura;
8. fecha com um relatório sempre no mesmo formato.

Ela é **defensiva**: não entrega ataque pronto, não trabalha em sistema de terceiros e nunca declara algo "100% seguro".

---

## 2. Arquivos criados e alterados

### Criados

| Arquivo | Para quê |
|---|---|
| [`skills/vulnerability-analysis/SKILL.md`](skills/vulnerability-analysis/SKILL.md) | O roteiro de 8 etapas que o agente segue, com `name`, `description`, regras defensivas e o formato fixo de relatório |
| [`skills/vulnerability-analysis/README.md`](skills/vulnerability-analysis/README.md) | Explica a skill para pessoas |
| [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md) | Vulnerabilidade, ameaça, risco, tríade CIA, rubrica de severidade, SQL Injection, boas práticas, avaliação de servidor Linux exposto |
| [`lab/`](lab/) | Laboratório de testes (veja a seção 4) |
| [`docs/simulacoes/`](docs/simulacoes/) | Conversas simuladas com o agente (veja a seção 7) |
| [`docs/README-base-dio-agent.md`](docs/README-base-dio-agent.md) | O README original do repositório base, preservado |

### Alterados

| Arquivo | O que mudou |
|---|---|
| [`AGENTS.md`](AGENTS.md) | (1) nova linha na tabela de skills: **Análise de vulnerabilidades**; (2) `security-basics.md` na lista da base de conhecimento; (3) novo limite: "Segurança só em escopo próprio" |
| [`agent/persona.md`](agent/persona.md) | Nova seção **Modo mentor de segurança**: pergunta antes de agir, pensa em risco, defende e não ataca, honesto sobre limites |
| [`docs/README-base-dio-agent.md`](docs/README-base-dio-agent.md) | Linha da nova skill na tabela de skills (o `skills/README.md` pede registro no `AGENTS.md` e no README) |



---

## 3. Como rodar o agente no harness

O harness usado é o **Hermes**, como na aula. A instalação segue a documentação oficial: https://hermes-agent.nousresearch.com/docs

```bash
git clone <URL-deste-repositorio>
cd dio-agent-appsec          # IMPORTANTE: abra o terminal NESTA pasta
hermes                       # o harness lê o AGENTS.md sozinho
```

> ⚠️ O `hermes` precisa ser iniciado num terminal aberto **na pasta do projeto**. Aberto em outro lugar, ele não encontra o `AGENTS.md`, a skill nem o conhecimento, conforme foi explicado na aula de Isadora Ferrão, como em erro prático.

Depois é só conversar. Exemplos:

- "Atue como especialista em AppSec. Analisa o `app.py` do meu laboratório."
- "Tenho um servidor Ubuntu de laboratório exposto na internet. O que devo fazer?"
- "Corrigi o código. Faz uma nova varredura?"

---

## 4. O laboratório (passo a passo do que foi feito)

Tudo roda **na mesma máquina**, em `127.0.0.1`, com dois papéis separados:

| Papel | O que é | Arquivo |
|---|---|---|
| **Vítima** (VM de laboratório) | Aplicação de login com SQLite | [`lab/app_vulneravel/app.py`](lab/app_vulneravel/app.py) |
| **Atacante** (VM atacante) | Script de testes de SQL Injection | [`lab/atacante/sqli_teste.py`](lab/atacante/sqli_teste.py) |
| **Varredura** | Verificador estático didático (AST do Python) | [`lab/scanner/scan_sqli.py`](lab/scanner/scan_sqli.py) |
| **Versão corrigida** | Mesma aplicação com consulta parametrizada | [`lab/app_corrigido/app.py`](lab/app_corrigido/app.py) |
| **Orquestração** | Roda tudo e grava as evidências | [`lab/run_lab.sh`](lab/run_lab.sh) |

Usuários fictícios no banco: `vini` (perfil user), `vini1` (user) e `vini2` (admin). As senhas são de teste e só existem no laboratório.

**Cuidados de segurança do laboratório**

- Os servidores escutam só em `127.0.0.1`, nunca em `0.0.0.0`.
- O script atacante **recusa** qualquer alvo que não seja `127.0.0.1` ou `localhost` (evidência em [`06_guarda_alvo_externo.txt`](lab/evidencias/06_guarda_alvo_externo.txt)).
- O banco é em memória: some quando o servidor para.

Para repetir tudo:

```bash
cd lab
./run_lab.sh          # precisa só de Python 3 (sem instalar nada)
```

### Etapa 1: o código vulnerável

A falha está em [`lab/app_vulneravel/app.py`](lab/app_vulneravel/app.py): a consulta é montada **juntando** o que a pessoa digitou (linha 43) e executada na linha 52.

```python
query = ("SELECT id, username, role FROM users WHERE username = '"
         + username + "' AND password = '" + password + "'")
row = CONN.execute(query).fetchone()
```

### Etapa 2: varredura antes

```
Varredura de app_vulneravel/app.py
  [ALTO] linha 52: execute() usa 'query', montada por concatenacao/formatacao na linha 43  (CWE-89: SQL Injection)
  Total: 1 achado(s).
```

Evidência: [`01_varredura_antes.txt`](lab/evidencias/01_varredura_antes.txt)

### Etapa 3: o ataque contra o app vulnerável (execução real)

O atacante rodou 8 casos. Resultado: **4 de 8 com o comportamento esperado, 4 falhas** ([`02_ataque_vulneravel.txt`](lab/evidencias/02_ataque_vulneravel.txt)).

| Caso | Entrada | Resultado no app vulnerável |
|---|---|---|
| T1 | `vini` + senha correta | Aceito (esperado) |
| T2 | `vini` + senha errada | Negado (esperado) |
| T3 | usuário `vini' --` | ❌ **Burlou o login** como `vini`, sem senha |
| T4 | senha `' OR '1'='1` | ❌ **Burlou o login** sem credencial válida |
| T5 | `UNION SELECT` lendo o admin | ❌ **Vazou** `vini2:senha-lab-admin` com perfil admin |
| T6 | usuário `vini'` (erro proposital) | ❌ Devolveu o **erro interno do banco** ao cliente |
| T7, T8 | `vini1` e `vini2` legítimos | Aceitos (esperado) |

O log do servidor ([`02b_log_servidor_vulneravel.txt`](lab/evidencias/02b_log_servidor_vulneravel.txt)) mostra o SQL realmente executado. É a prova do mecanismo: no T4, por exemplo, o banco recebeu `WHERE username = 'x' AND password = '' OR '1'='1'`, e a condição `OR '1'='1'` é sempre verdadeira.

### Etapa 4: a análise (MITRE ATT&CK)

- **Falha:** SQL Injection, CWE-89, categoria Injection do OWASP Top 10.
- **Técnica ATT&CK:** tática *Initial Access*, **T1190 Exploit Public-Facing Application**. Quando a falha serve para entrar como outra pessoa, relaciona-se também com **T1078 Valid Accounts**. No laboratório a aplicação não é pública: a técnica indica o risco **se** ela fosse publicada.
- **Tríade CIA:** confidencialidade (T5 leu uma credencial), integridade (login burlado) e disponibilidade (efeito menor).
- **Severidade:** *Baixa* no laboratório (impacto baixo, probabilidade baixa). *Crítica* se exposta com dados reais (impacto alto, probabilidade alta).

### Etapa 5: a correção

[`lab/app_corrigido/app.py`](lab/app_corrigido/app.py) aplica duas mudanças ([diff completo](lab/evidencias/05_diff_correcao.txt)):

1. **Consulta parametrizada** (correção principal): o SQL fica fixo, com `?`, e os valores vão separados.
   ```python
   query = "SELECT id, username, role FROM users WHERE username = ? AND password = ?"
   row = CONN.execute(query, (username, password)).fetchone()
   ```
2. **Erro genérico ao cliente** (reforço): o detalhe do banco não sai mais da aplicação.

### Etapa 6: validação (execução real)

- Varredura depois: `Nenhum SQL montado por concatenacao/formatacao encontrado.` ([`03_varredura_depois.txt`](lab/evidencias/03_varredura_depois.txt))
- Mesmo ataque, mesmos 8 casos: **8 de 8 com o comportamento esperado, 0 falhas** ([`04_ataque_corrigido.txt`](lab/evidencias/04_ataque_corrigido.txt)).
- Os logins legítimos de `vini`, `vini1` e `vini2` continuam funcionando.
- No log do servidor ([`04b_log_servidor_corrigido.txt`](lab/evidencias/04b_log_servidor_corrigido.txt)) o payload aparece como **parâmetro**, nunca como parte do SQL.

**Resumo antes x depois**

| Medida | Vulnerável | Corrigido |
|---|---|---|
| Achados da varredura estática | 1 | 0 |
| Casos de teste com comportamento esperado | 4/8 | 8/8 |
| Burlas de login | 3 | 0 |
| Erro interno exposto | Sim | Não |
| Logins legítimos funcionando | 3/3 | 3/3 |

**O que a varredura não prova:** ela só enxerga o padrão de concatenação. Não encontra outras classes de falha e pode ter falsos positivos e negativos. Risco residual conhecido: as senhas continuam em **texto puro** no banco (não é SQL Injection, mas é um risco de confidencialidade; o próximo passo seria hash com salt).

---

## 5. A melhoria escolhida

Escolhi a ideia **"fazer a análise sair sempre no mesmo formato, com impacto, probabilidade e severidade, para comparar casos"**.

Como ficou:

- O passo 8 da skill exige um **relatório fixo** (contexto, achado, como a falha funciona, ATT&CK, tríade, impacto, probabilidade, severidade, correção principal, reforços, como validar, risco residual).
- A **rubrica** de impacto, probabilidade e a **matriz de severidade** estão em [`security-basics.md`](agent/knowledge/security-basics.md), então a mesma régua vale para qualquer caso.
- A rubrica obriga a justificar cada nível **com o contexto** do estudante. Por isso o mesmo código aparece como severidade Baixa no laboratório e Crítica em produção exposta.
- Dois casos de teste já usam o formato, para comparação: o `app.py` ([simulação 1](docs/simulacoes/01-analise-do-app-py.md)) e o servidor Ubuntu ([simulação 3](docs/simulacoes/03-servidor-ubuntu-exposto.md)).

Extra feito além do pedido: o **scanner estático** em `lab/scanner/`, que dá uma evidência objetiva do antes e depois.

---

## 6. Como a skill foi pensada

- **Roteiro, não resposta pronta.** O `SKILL.md` descreve etapas e regras. Não contém payloads nem soluções prontas.
- **Contexto antes de comando.** A etapa 2 só avança depois de ouvir ambiente, exposição e dados.
- **Escopo próprio.** A etapa 1 confirma que o alvo é do estudante ou de laboratório. Há uma lista explícita de "o que você não faz".
- **Escada de correção.** Primeiro o estudante tenta; depois o princípio; por fim o trecho mínimo antes e depois.
- **Honestidade.** Todo relatório termina com o risco residual.

---

## 7. Evidências e transparência

| Tipo | Onde | Natureza |
|---|---|---|
| Varreduras, ataques, logs de servidor e diff | [`lab/evidencias/`](lab/evidencias/) | **Reais.** Saída da execução do laboratório local |
| Conversas com o agente (análise, correção, servidor Ubuntu, comparação com chat genérico) | [`docs/simulacoes/`](docs/simulacoes/) | **Simuladas.** Escritas à mão para ilustrar o comportamento esperado |

As quatro conversas em `docs/simulacoes/` **não são capturas do Hermes**. Cada uma traz um aviso no topo. O que elas afirmam sobre o código (linhas, resultados dos testes) vem das evidências reais, mas as falas do agente são ilustrativas.

> 📸 **Para o portfólio:** rode o Hermes de verdade na pasta do projeto e substitua as simulações por prints reais: (1) a análise do `app.py`, (2) as perguntas de contexto sobre o servidor Ubuntu, (3) a mesma pergunta em um chat genérico, lado a lado. Evidência real pesa mais no portfólio.

---

## 8. Estrutura do repositório

```
dio-agent-appsec/
├── README.md                          Este arquivo
├── AGENTS.md                          Definição do agente (alterado)
├── CLAUDE.md                          Atalho para o Claude Code (do base)
├── agent/
│   ├── persona.md                     Persona (alterado: Modo mentor de segurança)
│   └── knowledge/
│       ├── dio-platform.md            (do base)
│       ├── learning-experiences.md    (do base)
│       └── security-basics.md         NOVO
├── skills/
│   ├── ...                            Skills do base
│   └── vulnerability-analysis/        NOVA
│       ├── SKILL.md
│       └── README.md
├── lab/                               NOVO
│   ├── app_vulneravel/app.py
│   ├── app_corrigido/app.py
│   ├── atacante/sqli_teste.py
│   ├── scanner/scan_sqli.py
│   ├── run_lab.sh
│   └── evidencias/                    Saídas reais
└── docs/
    ├── README-base-dio-agent.md       README original
    ├── glossary.md, youcom-mcp.md     (do base)
    └── simulacoes/                    NOVO (conversas ilustrativas)
```




