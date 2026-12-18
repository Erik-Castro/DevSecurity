---
layout: default
title: "02-metodologia-planejamento"
---

# Capitulo 2 — Metodologia e Planejamento

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Converter pedidos vagos em perguntas de inteligencia mensuraveis.
- Definir escopo, restricoes e criterios de parada antes da coleta.
- Montar um plano de coleta com PIRs, fontes, metodo e risco.
- Escolher tecnicas proporcionais ao objetivo.
- Criar um modelo de documentacao para cada caso OSINT.
- Planejar pivoting sem perder rastreabilidade.
- Estimar tempo, esforco, prioridade e necessidade de autorizacao.
- Definir como validar, reportar e arquivar o resultado.
- Evitar sobrecoleta, vies e deriva de escopo.
- Aplicar uma metodologia reproduzivel a casos reais e hipoteticos.

---

## 2.1 Por que planejar antes de coletar

A tentacao em OSINT e comecar imediatamente: buscar o nome, rodar a ferramenta, abrir dezenas de abas. Isso produz volume, mas nao necessariamente inteligencia.

Sem planejamento, ocorrem quatro falhas tipicas:

1. **Deriva de escopo**: a investigacao cresce sem limite.
2. **Sobrecoleta**: dados sao guardados "porque podem ser uteis".
3. **Baixa rastreabilidade**: ninguem sabe de onde veio cada achado.
4. **Conclusao prematura**: o primeiro dado encontrado vira "resposta".

Planejar transforma OSINT em processo auditavel.

### 2.1.1 Exemplo de pedido vago

```text
Solicitacao: "Precisamos saber o que existe de informacao publica sobre a marca X na internet."
```

Interpretacoes possiveis:

- dominios e subdominios;
- perfis falsos em redes sociais;
- documentos indexados;
- vazamento de credenciais;
- noticias negativas;
- menções em foruns;
- produtos falsificados;
- campanhas de phishing.

Sem PIRs, cada analista persegue um caminho diferente.

### 2.1.2 Versao planejada

```yaml
objective: "Identify public technical exposure related to brand X during authorized assessment"
scope:
  domains:
    - "brandx.example"
  platforms:
    - "public web search"
    - "DNS/certificate sources"
    - "public document search"
out_of_scope:
  - "private messages"
  - "dark web purchase of leaked data"
  - "social engineering"
pirs:
  - "Which official domains and subdomains are publicly visible?"
  - "Which public documents expose sensitive corporate information?"
  - "Which public profiles appear to impersonate the brand?"
deliverables:
  - "findings table"
  - "evidence log"
  - "recommended remediation actions"
```

---

## 2.2 Metodologia OSINT em 7 etapas

A metodologia usada neste manual e simples o suficiente para ser usada em campo e rigorosa o bastante para auditoria.

```text
1. Entender a necessidade
2. Definir escopo e limite
3. Formular PIRs
4. Montar plano de coleta
5. Coletar e registrar
6. Analisar e correlacionar
7. Reportar e arquivar
```

### 2.2.1 Etapa 1 — Entender a necessidade

Perguntas:

- Quem pediu?
- Qual decisao sera tomada com o resultado?
- Qual o prazo?
- O que ja se sabe?
- O que nao se deve fazer?
- Quais sao as consequencias de um erro?

Exemplo:

```text
Decisao: bloquear ou nao um dominio suspeito em firewall corporativo.
Prazo: 2 horas.
Consequencia de erro: bloqueio de servico legitimo.
Requisito: confianca alta e evidencia de dns/certificado/conteudo.
```

### 2.2.2 Etapa 2 — Definir escopo e limite

Escopo escrito evita que a investigacao vire pescaria.

Modelo:

```markdown
# Scope Statement

## Stakeholders
- Requester:
- Analyst:
- Approver:

## Objective
- One-sentence objective.

## In Scope
- Domains:
- Platforms:
- Timeframe:
- Data types:

## Out of Scope
- Private systems:
- Persons not directly relevant:
- Prohibited techniques:

## Legal/Ethical Constraints
- Applicable law/policy:
- Authorization reference:
- Privacy notes:

## Stop Conditions
- New target outside scope:
- Sensitive personal data found:
- Request for abusive action:
- Resource limit reached:
```

### 2.2.3 Etapa 3 — Formular PIRs

PIR significa **Priority Intelligence Requirement**. Na pratica, e uma pergunta prioritaria que a investigacao precisa responder.

Bom PIR:

```text
Which public subdomains of example.org are currently resolving to IP addresses?
```

Mau PIR:

```text
Find everything about the company.
```

Caracteristicas de bom PIR:

- especifico;
- observavel;
- respondivel com fontes definidas;
- tem criterio de conclusao;
- nao exige dados desnecessarios.

### 2.2.4 Etapa 4 — Montar plano de coleta

Plano de coleta liga cada PIR a fontes e metodos.

| PIR | Fonte | Metodo | Risco | Criterio de parada |
|---|---|---|---|---|
| Public subdomains | CT logs, DNS | Passive query | Baixo | 2 consultas sem novos resultados |
| Exposed docs | Search engines | Query com site: e filetype: | Medio | 20 resultados relevantes revisados |
| Impersonation | Redes publicas | Busca por nome e logo | Medio | plataformas priorizadas revisadas |

### 2.2.5 Etapa 5 — Coletar e registrar

Cada coleta deve gerar evidencia rastreavel.

Registro minimo:

```yaml
evidence_id: "EV-0001"
source: "https://example.org"
query: "site:example.org filetype:pdf"
collected_at: "2026-12-18T12:00:00Z"
method: "manual browser search"
result_summary: "3 public PDFs found"
```

### 2.2.6 Etapa 6 — Analisar e correlacionar

A analise responde ao PIR e classifica confianca.

```text
PIR: Which subdomains exist?
Achado: admin.example.org aparece em CT e resolve via DNS.
Confianca: alta.
Interpretacao: subdominio publico existe.
Nao concluir: painel e vulneravel ou pertence ao alvo sem validacao.
```

### 2.2.7 Etapa 7 — Reportar e arquivar

Relatorio deve conter:

- resposta direta aos PIRs;
- evidencias;
- confianca;
- limites;
- recomendacoes.

Arquivamento:

- manter estrutura do caso;
- aplicar retencao;
- registrar quem acessou;
- remover dados irrelevantes.

---

## 2.3 PIRs: do pedido a pergunta operacional

### 2.3.1 Formula ABCD

Use o modelo ABCD para escrever PIRs:

- **A**tivo ou assunto;
- **B**usca/fonte;
- **C**ondicao observavel;
- **D**ecisao apoiada.

Exemplo:

```text
A: dominio exemplo.org
B: certificados publicos e DNS
C: nomes que resolvem ou possuem certificado ativo
D: decidir quais entradas precisam ser revisadas pelo time de ativos
```

PIR resultante:

```text
Which public hostnames under exemplo.org have DNS or certificate evidence and require asset validation?
```

### 2.3.2 Exercicio de conversao

Pedido:

```text
"Tem alguma coisa vazada por ai?"
```

PIRs possiveis:

```text
PIR-1: Are public code repositories exposing secrets attributed to the organization?
PIR-2: Are public documents indexed with internal email addresses?
PIR-3: Are paste sites referencing corporate domains in breach-related context?
```

Cada PIR e respondivel e limitado.

### 2.3.3 Priorizacao de PIRs

Nem toda pergunta tem o mesmo valor. Priorize por:

- impacto;
- urgencia;
- facilidade de resposta;
- risco da coleta;
- custo.

Matriz simples:

| PIR | Impacto | Urgencia | Risco | Prioridade |
|---|---|---|---|---|
| Public admin panel | Alto | Alta | Baixo | P1 |
| Historical logo usage | Baixo | Baixa | Baixo | P3 |
| Possible credential leak | Alto | Alta | Medio | P1 |
| Academic mentions | Baixo | Baixa | Baixo | P4 |

### 2.3.4 Criterio de conclusao

Todo PIR precisa de definicao de "pronto".

Exemplo:

```text
PIR-1 pronto quando:
- consultadas duas fontes de certificado;
- feita consulta DNS para cada subdominio candidato;
- resultados duplicados removidos;
- confianca atribuida por achado;
- evidencias salvas.
```

Sem criterio de conclusao, a busca nunca termina.

---

## 2.4 Plano de coleta detalhado

### 2.4.1 Estrutura recomendada

```markdown
# Collection Plan — CASE ID

## Objective
- ...

## PIRs and Sources
| PIR | Source | Query/Method | Constraints | Stop Condition |
|---|---|---|---|---|

## Tools
- Tool:
- Version:
- Purpose:
- Risk:

## Evidence Handling
- Naming convention:
- Storage:
- Hash:
- Retention:

## Privacy Controls
- Fields allowed:
- Fields prohibited:
- Masking rules:

## Authorization
- Reference:
- Approver:
- Date:

## Reporting
- Format:
- Audience:
- TLP:
```

### 2.4.2 Exemplo preenchido

```markdown
# Collection Plan — CASE-OSINT-002

## Objective
Assess public technical exposure of example.org for defensive remediation.

## PIRs and Sources
| PIR | Source | Query/Method | Constraints | Stop Condition |
|---|---|---|---|---|
| DNS records | Public DNS | dig queries | No zone transfer attempts | All common record types checked |
| Subdomains | CT logs | wildcard query | No active scanning | Two sources agree/no new result |
| Public docs | Search engine | site:example.org filetype:pdf | No download of unrelated files | First 50 relevant results reviewed |

## Tools
- dig: DNS lookup
- curl: public HTTP header retrieval
- browser: visual confirmation

## Evidence Handling
- Naming: EV-YYYY-NNN
- Storage: encrypted case folder
- Hash: sha256sum for exported artifacts

## Privacy Controls
- Allowed: corporate emails in documents when directly relevant
- Prohibited: personal addresses, private phone numbers
- Masking: corporate emails in executive summary

## Authorization
- Ticket: SEC-2026-100

## Reporting
- Format: Markdown + finding table
- Audience: security engineering
- TLP: AMBER
```

### 2.4.3 TLP e compartilhamento

TLP (Traffic Light Protocol) e comum em inteligencia:

| Cor | Significado |
|---|---|
| WHITE | Divulgacao publica permitida |
| GREEN | Compartilhamento restrito a comunidade |
| AMBER | Compartilhamento limitado a participantes com necessidade de conhecimento |
| RED | Compartilhamento estritamente individual |

Use TLP no relatorio quando a audiencia for multipla.

```yaml
tlp: "AMBER"
handling: "Do not redistribute outside authorized recipients."
```

---

## 2.5 Priorizacao e tempo

OSINT pode consumir tempo infinito. Defina orcamento.

### 2.5.1 Estimativa simples

| Etapa | Tempo estimado | Observacao |
|---|---|---|
| Planejamento | 30-60 min | Essencial em casos complexos |
| Coleta inicial | 1-4 h | Depende do numero de fontes |
| Validacao | 1-3 h | Costuma ser subestimada |
| Correlacao | 1-2 h | Grafos/timeline |
| Relatorio | 1-2 h | Depende da audiencia |

### 2.5.2 Regra do valor decrescente

As primeiras fontes costumam responder grande parte da pergunta. Depois, o ganho cai.

```text
Fonte 1: 50% do valor
Fonte 2: 25%
Fonte 3: 15%
Fonte 4: 5%
Fonte 5+: 5%
```

Pare quando:

- PIRs estao respondidos;
- novas fontes nao adicionam valor;
- custo/risco aumenta;
- escopo comeca a derivar.

### 2.5.3 Priorizacao MoSCoW adaptada

| Categoria | Significado | Exemplo |
|---|---|---|
| Must | Precisa ser respondido | Subdominios publicos |
| Should | Importante, mas nao bloqueante | Documentos indexados antigos |
| Could | Nice to have | Menções em foruns |
| Won't | Fora deste ciclo | Analise forense de dispositivo |

---

## 2.6 Pivoting planejado

Pivoting e usar um dado para encontrar outro. E poderoso, mas pode sair do escopo.

### 2.6.1 Tipos de pivot

| De | Para | Exemplo |
|---|---|---|
| Dominio | IP/ASN | `example.org` -> IP |
| IP | outros dominios | IP compartilhado -> hostnames |
| Certificado | subdominios | SAN list |
| Email | dominio | `user@example.org` |
| Username | perfis | handle em redes publicas |
| Hash | arquivos | hash em paste/public index |
| URL | paginas relacionadas | links/crawlers |
| Metadado | autor/software | autor de PDF |

### 2.6.2 Regra do pivot responsavel

Antes de cada pivot:

```text
[ ] O novo dado e necessario para um PIR?
[ ] O pivot permanece no escopo?
[ ] Existe risco de associacao incorreta?
[ ] Vou registrar a relacao e confianca?
[ ] O novo alvo exige autorizacao adicional?
```

### 2.6.3 Exemplo de arvore de pivot

```text
Seed: example.org
|
+-- DNS A -> 203.0.113.10
|   |
|   +-- ASN -> AS64500
|   +-- reverse DNS -> mail.example.org
|
+-- CT log -> admin.example.org
|   |
|   +-- HTTP title -> "Admin Login"
|
+-- Search -> public PDF
    |
    +-- metadata -> "Internal - Sales"
```

Cada aresta precisa de evidencia:

```yaml
from: "example.org"
to: "203.0.113.10"
relation: "resolves_to"
source: "dig A example.org"
confidence: "high"
timestamp: "2026-12-18T10:00:00Z"
```

### 2.6.4 Pivots proibidos ou restritos

- de username para tentativa de acesso em contas;
- de email para envio de phishing;
- de IP para varredura agressiva sem autorizacao;
- de documento para explorar vulnerabilidade em software citado.

---

## 2.7 Documentacao de caso

### 2.7.1 Estrutura de diretorio

```text
CASE-OSINT-003/
├── notes/
│   ├── objective.md
│   ├── scope.md
│   ├── pirs.md
│   └── decisions.md
├── logs/
│   ├── collection.log
│   ├── tool-versions.txt
│   └── errors.log
├── evidence/
│   ├── EV-0001.json
│   ├── EV-0002.html
│   └── EV-0003.sha256
├── exports/
├── screenshots/
└── reports/
    ├── draft.md
    └── final.md
```

### 2.7.2 Convencao de nomes

```text
EV-YYYY-NNN.json
FIND-YYYY-NNN.md
PIR-NN.md
```

Exemplo:

```text
EV-2026-001-ct-log.json
FIND-2026-001-admin-subdomain.md
```

### 2.7.3 Notas de decisao

Registre decisoes importantes, especialmente quando ha ambiguidade.

```markdown
# Decision Log

## DEC-001 — Exclude forum data
Date: 2026-12-18
Decision: Do not use anonymous forum claims as evidence for ownership.
Reason: Source reliability low and no corroboration.
Impact: Confidence remains low; not included in executive summary.
```

### 2.7.4 Diario de coleta

```markdown
# Collection Log

| Time | Action | Source | Result | Evidence ID |
|---|---|---|---|---|
| 10:00 | dig A example.org | DNS | 203.0.113.10 | EV-0001 |
| 10:05 | CT wildcard query | crt.sh | 12 hostnames | EV-0002 |
```

---

## 2.8 Riscos e criterios de parada

### 2.8.1 Riscos operacionais

| Risco | Sinal | Acao |
|---|---|---|
| Deriva de escopo | Novos alvos sem relacao ao PIR | Voltar ao plano |
| Dado pessoal sensivel | Documento com saude/politica | Parar e minimizar |
| ToS/rate limit | HTTP 429/403 repetido | Reduzir taxa/parar |
| Ferramenta desconhecida | Codigo nao revisado | Isolar/revisar |
| Conflito de evidencia | Fonte A contradiz B | Baixar confianca e investigar |

### 2.8.2 Criterios de parada

```text
[ ] Todos os PIRs Must foram respondidos.
[ ] Evidencias estao salvas e hasheadas.
[ ] Nenhuma acao fora do escopo foi executada.
[ ] Dados pessoais irrelevantes foram descartados.
[ ] Relatorio foi revisado quanto a confianca.
```

### 2.8.3 Quando parar imediatamente

- receber pedido de doxxing;
- descobrir vitima de violencia/ameaca;
- evidencia de crime em andamento com risco a vida;
- solicitacao para usar credenciais;
- coleta causando impacto em servico;
- erro legal/contratual evidente.

Nesses casos, interrompa, documente e escale conforme politica.

---

## 2.9 Exemplo completo de planejamento

### 2.9.1 Cenario

Uma organizacao pediu uma avaliacao defensiva de exposicao publica de sua marca. O pedido inclui dominios, documentos e perfis de redes sociais.

### 2.9.2 Declaracao

```text
Objetivo: identificar exposicoes publicas que possam facilitar phishing, fraude ou engenharia social contra a organizacao e seus clientes.
Autorizacao: ticket GOV-2026-221.
Escopo: dominios corporativos listados, paginas publicas oficiais, documentos publicamente indexados e perfis publicos que usam identificadores oficiais da marca.
Fora de escopo: contas privadas, mensagens privadas, sistemas internos, dados de clientes, tentativas de login.
```

### 2.9.3 PIRs

```text
PIR-1 (Must): Which official domains and subdomains are publicly visible?
PIR-2 (Must): Which public documents expose internal email addresses or sensitive terms?
PIR-3 (Should): Which public social profiles claim official brand identity?
PIR-4 (Must): Which findings have evidence sufficient for remediation?
```

### 2.9.4 Plano

| PIR | Fontes | Metodo | Seguranca |
|---|---|---|---|
| PIR-1 | DNS, CT, search | consultas passivas | registrar timestamp |
| PIR-2 | search, public docs | query controlada | baixar apenas relevantes |
| PIR-3 | plataformas publicas | busca por nome/identificador | nao interagir com perfis |
| PIR-4 | evidencias | matriz de confianca | revisar por analista |

### 2.9.5 Execucao resumida

```bash
# Example: baseline case setup
CASE_ID="CASE-2026-OSINT-010"
BASE="$HOME/osint-lab/cases/$CASE_ID"
mkdir -p "$BASE"/{notes,logs,evidence,exports,reports,screenshots}

printf '%s\n' 'Identify public exposure that could facilitate phishing or fraud.' > "$BASE/notes/objective.md"
printf '%s\n' 'In scope: official domains and public documents.' > "$BASE/notes/scope.md"
printf '%s\n' 'Out of scope: private accounts, systems, credentials, customer data.' >> "$BASE/notes/scope.md"
```

### 2.9.6 Relatorio final esperado

```text
1. Resumo executivo com 3-5 achados.
2. Tabela de evidencias com IDs.
3. Confianca por achado.
4. Exposicoes que exigem acao imediata.
5. Recomendacoes de remediacao e prevencao.
6. Anexo com metodo, fontes e limites.
```

---

## 2.10 Modelo de matriz RACI para OSINT

Em equipes, defina responsabilidades.

| Atividade | R (Responsavel) | A (Aprovador) | C (Consultado) | I (Informado) |
|---|---|---|---|---|
| Definir escopo | Analista lider | Gestor | Juridico/privacidade | Time |
| Coletar dados | Analista | Lider | Seguranca | Requisitante |
| Analisar evidencias | Analista | Lider | Especialista | Requisitante |
| Aprovar publicacao | Gestor | Juridico | Comunicacao | Time |
| Remediar exposicao | Time de ativos | Gestor | Seguranca | Requisitante |

Essa matriz evita que o analista tome decisoes fora da sua alçada.

---

## 2.11 Qualidade do planejamento

### 2.11.1 Checklist de plano

```text
[ ] Objetivo em uma frase
[ ] Requisitante e aprovador identificados
[ ] Escopo e fora de escopo escritos
[ ] PIRs priorizados
[ ] Fontes e metodos associados
[ ] Criterios de parada definidos
[ ] Autorizacao documentada
[ ] Regras de privacidade definidas
[ ] Formato de entrega definido
[ ] TLP definido
```

### 2.11.2 Erros de planejamento

| Erro | Correcao |
|---|---|
| PIR muito amplo | Dividir em perguntas observaveis |
| Sem fora de escopo | Escrever explicitamente o que nao sera feito |
| Sem aprovador | Obter aprovacao antes de coletar |
| Sem criterio de parada | Definir condicoes de conclusao |
| Sem TLP | Definir como o relatorio pode circular |
| Sem plano de privacidade | Minimizar campos e mascarar |

---

## 2.12 Relacao entre metodologia e ferramentas

Ferramentas entram no plano, nao antes dele.

```text
Pergunta -> PIR -> Fonte -> Ferramenta -> Evidencia -> Analise -> Relatorio
```

Exemplo:

```text
Pergunta: existem subdominios publicos esquecidos?
PIR: quais hostnames aparecem em fontes publicas?
Fonte: CT logs e DNS.
Ferramenta: curl/jq, dig.
Evidencia: JSON + saida DNS com hash.
Analise: lista unica com confianca.
Relatorio: itens para validacao de inventario.
```

Se a ferramenta nao ajuda a responder ao PIR, ela e ruido.

---

## 2.13 Casos de uso de metodologia

### 2.13.1 Resposta a incidente

```text
Objetivo: entender exposicao publica de dominio usado em campanha.
PIRs:
- qual infraestrutura publica esta associada?
- ha certificados recentes?
- ha documentos publicos com o mesmo dominio?
Restricoes: nenhuma tentativa de acesso, nenhuma exploracao.
Saida: IOC enriquecido com confianca.
```

### 2.13.2 Jornalismo de verificacao

```text
Objetivo: verificar origem de imagem atribuida a evento.
PIRs:
- a imagem aparece em publicacoes anteriores?
- ha metadados ou marcas visuais?
- ha fontes independentes com mesmo contexto?
Restricoes: nao publicar dados pessoais de pessoas sem relevancia.
Saida: relatorio com "verificado", "inconclusivo" ou "falso".
```

### 2.13.3 Prevencao a fraude

```text
Objetivo: avaliar uso indevido de marca em perfis publicos.
PIRs:
- quais perfis usam nome/logo oficial?
- ha links para dominios fora da organizacao?
- ha evidencia de solicitacao de dados a clientes?
Restricoes: nao interagir com perfis; nao acessar contas privadas.
Saida: lista para avaliacao juridica/takedown.
```

---

## 2.14 Exercicios

1. Converta cada pedido em PIRs mensuraveis:
   - "Descubra se tem vazamento";
   - "Veja o que falam da empresa";
   - "Ache perfis falsos";
   - "Descubra servidores expostos".

2. Escreva um escopo completo para uma investigacao autorizada de exposicao de dominio.

3. Monte uma tabela ligando PIR, fonte, metodo, risco e parada.

4. Crie uma arvore de pivot com 10 nos e classifique cada relacao.

5. Defina TLP e regras de compartilhamento para um relatorio com dados sensiveis.

6. Escreva tres criterios de parada e tres criterios de parada imediata.

7. Crie uma estrutura de diretorio de caso e documente uma decisao.

8. Revise um plano hipotetico e aponte sobrecoleta.

---

## Referencias

- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- FIRST, Traffic Light Protocol.
- ENISA Threat Intelligence process guidance.
- OWASP threat modeling and information gathering guidance.
- MITRE ATT&CK Reconnaissance tactics (for defensive context).
EOF
