---
layout: default
title: "09-identidade-email-usernames"
---

# Capitulo 9 — Identidade, Email e Usernames

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Definir correlacao de identidade com cautela e finalidade documentada.
- Distinguir identidade declarada de identidade atribuida por inferencia.
- Usar emails corporativos publicos como pista institucional sem expor pessoas.
- Correlacionar handles e usernames com criterio, reconhecendo homonimos.
- Avaliar a forca de cada sinal de titularidade antes de concluir.
- Aplicar niveis de confianca e linguagem proporcional em relatorios.
- Identificar exposicao corporativa de identificadores e encaminhar remediacao.
- Tratar dados pessoais publicos com minimizacao, retencao e seguranca.
- Mascarar emails e handles em relatorios conforme a audiencia.
- Registrar evidencias de identidade com rastreabilidade e hash.
- Evitar pivots abusivos, phishing, credential stuffing, brute force e bypass.
- Recusar pedidos de doxxing, vigilancia ou exposicao de terceiros.

---

## 9.1 Identidade digital em OSINT defensivo

Identidade digital, em OSINT etico, e um conjunto de identificadores publicos que podem ajudar a responder uma pergunta autorizada. Nao e uma ferramenta para revelar a vida privada de alguem.

### 9.1.1 Definicao cautelosa

```text
Correlacao responsavel de identidade:
reunir sinais publicos e verificaveis para avaliar se duas manifestacoes
aparentam pertencer ao mesmo titular, registrando confianca e incerteza.
```

Correlacao irresponsavel:

```text
Usar coincidencia de nome, foto ou cidade para afirmar quem e uma pessoa,
onde mora ou com quem se relaciona.
```

### 9.1.2 Identidade declarada x atribuida

| Tipo | Definicao | Exemplo | Cuidado |
|---|---|---|---|
| Declarada | A propria fonte afirma o vinculo | Perfil oficial com link no site da empresa | Ainda pode ser falso |
| Atribuida | Analista infere vinculo | Mesmo handle em duas plataformas | Exige corroboracao |
| Confirmada | Fonte oficial e independente confirma | Dominio corporativo publicado em comunicado | Pode mudar com o tempo |
| Contestada | Ha evidencia contraditoria | Dois perfis com o mesmo nome e links diferentes | Reduzir confianca |

### 9.1.3 Casos de uso apropriados

| Caso | Pergunta legitima | Limite |
|---|---|---|
| Protecao de marca | Existe perfil que usa identificador oficial indevidamente? | Nao interagir com o perfil |
| Exposicao corporativa | Emails institucionais aparecem em documentos publicos? | Mascarar e notificar |
| Resposta a incidente | Um handle publico cita dominio da organizacao? | Nao atribuir autoria sem prova |
| Antifraude | Um anuncio publico reutiliza dados oficiais? | Encaminhar ao time responsavel |
| Due diligence | Ha informacao publica relevante sobre entidade? | Evitar dados pessoais alheios |
| Conscientizacao | Usernames de colaboradores estao muito expostos? | Tratar de forma agregada |

Nenhum caso autoriza montar dossie, localizar residencia, vigiar rotina ou expor familias.

---

## 9.2 Limites eticos e legais antes da correlacao

Correlacao de identidade e uma das areas de maior risco do OSINT. Um erro aqui pode causar dano real a pessoa inocente.

### 9.2.1 Declaracao minima de escopo

```yaml
case_id: "CASE-OSINT-ID-009"
objective: "Review public corporate identifiers for exposure and impersonation indicators"
authorized_by: "security ticket SEC-2026-209"
scope:
  identifiers:
    - "exemplo.org"
    - "official brand handle"
  sources:
    - "public web pages"
    - "public documents"
    - "public profiles explicitly linked to the organization"
  time_window: "last 180 days"
out_of_scope:
  - "private individuals unrelated to the case"
  - "home addresses and phone numbers"
  - "family members and minors"
  - "private messages"
  - "credential use or login attempts"
rules:
  - "no doxxing"
  - "no stalking or monitoring of persons"
  - "no phishing or social engineering"
  - "no credential stuffing or brute force"
  - "no authentication bypass"
  - "no exploitation"
privacy:
  - "mask personal identifiers in all shared outputs"
stop_conditions:
  - "homonym ambiguity cannot be resolved"
  - "sensitive personal data found"
  - "request shifts to exposing a person"
```

### 9.2.2 Regras de ouro

```text
[ ] Coletar somente identificadores necessarios ao PIR.
[ ] Nao buscar endereco residencial, telefone privado ou familiares.
[ ] Nao usar senhas vazadas, credential stuffing ou brute force.
[ ] Nao enviar mensagens enganosas nem praticar phishing.
[ ] Nao burlar login, CAPTCHA ou qualquer controle de acesso.
[ ] Nao criar perfil falso para aproximacao.
[ ] Nao publicar nome completo de pessoa comum no relatorio.
```

### 9.2.3 Criterios de parada

Pare quando:

- a titularidade permanecer ambigua apos checagens razoaveis;
- o dado encontrado nao servir ao PIR;
- aparecer informacao sensivel sem relacao;
- o pedido mudar para "ache onde a pessoa mora";
- houver risco a menor de idade ou vitima;
- a plataforma sinalizar bloqueio.

### 9.2.4 Checklist pre-coleta

```text
[ ] PIRs escritos e limitados
[ ] Aprovador registrado
[ ] Identificadores oficiais listados
[ ] Pessoas fora de escopo definidas
[ ] Regras de nao interacao aceitas
[ ] Plano de mascaramento definido
[ ] Retencao definida
[ ] TLP definido
```

---

## 9.3 Emails corporativos como pista institucional

Um email publico pode dizer mais sobre a organizacao do que sobre a pessoa. Use essa perspectiva.

### 9.3.1 O que um email publico pode indicar

- dominio corporativo em uso;
- padrao de formatacao institucional;
- area ou funcao declarada publicamente;
- presenca em documento externo;
- ponto de contato oficial;
- possivel exposicao de endereco em material publicado.

### 9.3.2 O que um email nao prova

| Afirmacao | Status | Motivo |
|---|---|---|
| "O endereco pertence a pessoa X" | Nao provado sem fonte oficial | Nomes se repetem |
| "A pessoa e funcionaria atual" | Nao provado | Emails antigos permanecem indexados |
| "O email e privado" | Nao universal | Pode ser caixa institucional publica |
| "O dominio e do alvo" | A validar | Pode ser provedor ou parceiro |
| "O endereco permite acesso" | Falso | Email publico nao e credencial |

### 9.3.3 Exemplo seguro de leitura

```text
Documento publico hipotetico:
"Para suporte, escreva para suporte@exemplo.org."
```
```text
Registro no caso:
DominioPublico = exemplo.org (alto)
FuncaoDeclarada = suporte (alto para o texto observado)
TitularPessoal = nao coletado
UsoPosterior = incluir dominio no inventario de exposicao
```

### 9.3.4 Padroes de formatacao com cautela

Padroes como `nome.sobrenome@dominio` podem ajudar a entender documentacao institucional, mas nao devem ser usados para adivinhar contas de pessoas ou testar acesso.

```text
Errado: "O padrao e nome.sobrenome, entao vou testar outros emails no login."
Certo: "O padrao aparece em tres comunicados oficiais; registrar como convencao documental e encaminhar ao time de identidade."
```

### 9.3.5 Tabela de exposicao de emails

| Local | Tipo de exposicao | Risco | Acao |
|---|---|---|---|
| Comunicado oficial | Intencional | Baixo | Manter como referencia |
| PDF antigo | Metadado acidental | Medio | Republicar copia limpa |
| Lista de imprensa | Contato institucional | Baixo | Confirmar com o site oficial |
| Repositorio publico | Possivel erro | Medio-alto | Revogar ou corrigir |
| Forum de terceiro | Referencia externa | Medio | Nao atribuir autoria |
| Assinatura de email em captura | Dado pessoal | Alto | Mascarar e descartar |

---

## 9.4 Usernames e handles: correlacao cautelosa

Handles sao identificadores frageis. Podem ser reutilizados, abandonados, copiados ou ironicos.

### 9.4.1 Sinais de titularidade

Do mais forte para o mais fraco:

1. link explicito publicado em perfil oficial da organizacao;
2. comunicado institucional citando o handle;
3. mesmo endereco publico em documentos oficiais;
4. bio coerente e historico cronologico compativel;
5. identico handle em varias plataformas;
6. nome parecido ou foto semelhante;
7. coincidencia de lingua, horario ou interesses.

Os ultimos itens sao pistas fracas e nao sustentam atribuicao.

### 9.4.2 Homonimos

Todo handle comum pode pertencer a varias pessoas. Antes de correlacionar:

```text
[ ] O handle e exatamente o mesmo?
[ ] Ha link cruzado explicito?
[ ] As bios sao compativeis?
[ ] As fotos e linguas sao coerentes?
[ ] Ha contradicao de datas ou contexto?
[ ] Existe fonte oficial que confirme o vinculo?
```

### 9.4.3 Regra das tres checagens

1. **Checagem de origem**: onde o handle apareceu e quem publicou?
2. **Checagem de contexto**: o vinculo e declarado ou inferido?
3. **Checagem de contradicao**: algo sugere que nao e a mesma entidade?

Se a terceira checagem encontrar contradicao relevante, reduza a confianca.

### 9.4.4 Tabela de forca de sinal

| Sinal | Forca | Exemplo | Confianca resultante |
|---|---|---|---|
| Link oficial no site da empresa | Forte | Site lista `@marcaoficial` | Alta |
| Comunicado institucional | Forte | Noticia cita o handle | Alta |
| Mesmo handle em duas plataformas | Media | `@exemplo_dev` em A e B | Media |
| Mesmo nome exibido | Fraco | "Ana" em duas contas | Baixa |
| Mesma foto de perfil | Fraco-ironico | Imagem generica | Baixa |
| Horario parecido | Muito fraco | Postagens a noite | Muito baixa |

### 9.4.5 Registro de sinal

```yaml
signal_id: "SIG-009-001"
handle: "@exemplo_suporte"
platform: "platform A"
observed_on: "public profile"
declared_link: "https://exemplo.org"
corroboration:
  - "link from official website"
contradictions: []
confidence: "high for institutional association"
notes: "No personal data collected. No interaction performed."
```

---

## 9.5 Homonimos e falsos positivos

Falso positivo em correlacao de identidade e um dos erros mais danosos, porque gera acusacao ou exposicao indevida.

### 9.5.1 Exemplo classico

```text
Handle: "joaosilva_dev"
Conta A: perfil tecnico com link para exemplo.org
Conta B: perfil de jogos com foto diferente e lingua diferente
Conta C: perfil antigo sem atividade ha oito anos

Conclusao apressada (errada):
"Todas as contas pertencem ao mesmo joao."

Avaliacao correta:
- A tem vinculo institucional declarado.
- B nao tem link cruzado.
- C pode ser abandonada ou de outra pessoa.
- Nome e comum.

Resultado:
A = alta confianca institucional.
B e C = nao correlacionadas; descartar do relatorio.
```

### 9.5.2 Hipoteses alternativas

Sempre escreva pelo menos uma alternativa:

```text
Hipotese principal: duas contas pertencem ao mesmo titular institucional.
Alternativa 1: sao contas de areas diferentes com nomes parecidos.
Alternativa 2: uma e perfil oficial e outra e imitador.
Alternativa 3: uma foi abandonada e reaproveitada por terceiro.
```

### 9.5.3 Checklist anti-falso-positivo

```text
[ ] Escrevi a hipotese principal
[ ] Escrevi duas alternativas
[ ] Procurei contradicoes
[ ] Separei dado observado de inferencia
[ ] Nao usei nome comum como prova
[ ] Nao usei horario como prova
[ ] Marquei confianca por correlacao
[ ] Descartei contas sem relacao com o PIR
```

### 9.5.4 Regra de ouro

```text
Na duvida, nao correlacione.
Registre a pista como "possivel associacao, nao confirmada" e siga em frente.
```

---

## 9.6 Confianca e linguagem responsavel

A forma de escrever uma conclusao e tao importante quanto a conclusao em si.

### 9.6.1 Niveis de confianca aplicados

| Nivel | Criterio | Exemplo |
|---|---|---|
| Alta | Fonte oficial + corroboracao + sem contradicao | Handle listado no site institucional |
| Media | Duas fontes razoaveis, contexto coerente | Mesmo handle em plataforma e comunicado |
| Baixa | Uma fonte ou sinais fracos | Mesmo nome em duas contas |
| Nao confirmada | Contradicao relevante ou falta de base | Conta com mesmo nome e bio conflitante |

### 9.6.2 Frases a evitar e preferir

| Evite | Prefira |
|---|---|
| "Essa pessoa e a dona da conta" | "A conta declara vinculo com a organizacao" |
| "E o mesmo usuario" | "O handle coincide; titularidade nao confirmada" |
| "Ele trabalha na empresa" | "O perfil publico declara vinculo, pendente de confirmacao" |
| "Vazou o email dele" | "O dominio aparece em documento indexado" |
| "E um funcionario" | "Ha indicio publico de associacao institucional" |

### 9.6.3 Exemplo de registro de confianca

```yaml
finding_id: "F-009-01"
statement: "Handle @exemplo_suporte is linked to the organization"
evidence:
  - "official website link"
  - "public profile bio"
confidence: "high"
scope_note: "Institutional association only; no personal identity inferred"
language_rule: "No personal name in executive summary"
```

### 9.6.4 Quando reduzir confianca

- surge perfil oficial contradizendo o vinculo;
- o link externo aponta para dominio de terceiro;
- o historico mostra troca recente de identidade;
- ha mais de uma conta reivindicando o mesmo papel;
- a unica fonte e forum anonimo.

---

## 9.7 Exposicao corporativa de emails e identificadores

O foco deste capitulo e exposicao institucional, nao exposicao de pessoas.

### 9.7.1 Onde aparecem identificadores corporativos

- paginas de contato;
- comunicados e noticias;
- PDFs, apresentacoes e planilhas publicas;
- repositorios de codigo publicos;
- metadados de documentos;
- perfis institucionais;
- certificados e registros publicos;
- caches e arquivos historicos.

### 9.7.2 Como registrar sem expor

```text
Registro adequado:
"Tres enderecos no dominio exemplo.org aparecem em metadados de PDF publico.
Os valores foram mascarados. O arquivo original nao foi baixado integralmente."

Registro inadequado:
"Segue a lista completa dos emails e nomes encontrados no PDF."
```

### 9.7.3 Tabela de exposicao corporativa

| Identificador | Fonte publica | Impacto | Prioridade | Acao |
|---|---|---|---|---|
| Email de suporte | Pagina de contato | Esperado | P4 | Nenhuma |
| Email interno em PDF | Documento indexado | Medio | P2 | Republicar limpo |
| Handle institucional | Perfil publico | Baixo | P3 | Validar vinculo |
| Username em repositorio | Codigo publico | Medio | P2 | Revisar segredos |
| Lista de emails em planilha | Arquivo publico | Alto | P1 | Remover e notificar |

### 9.7.4 Remediacao responsavel

```text
1. Validar a exposicao uma vez.
2. Classificar impacto e confianca.
3. Identificar o responsavel pelo ativo.
4. Encaminhar por canal privado.
5. Nao usar credenciais encontradas.
6. Verificar a correcao com observacao minima.
7. Arquivar com retencao definida.
```

### 9.7.5 Se aparecer credencial

```text
Nao usar a credencial para entrar em qualquer sistema.
Nao testar a credencial em outros servicos.
Nao compartilhar o valor em canal amplo.
Registrar apenas o fato de que uma credencial parece exposta.
Encaminhar ao time de seguranca para revogacao e rotacao.
```

---

## 9.8 Tratamento responsavel de dados pessoais

Mesmo quando o identificador esta publico, o tratamento posterior continua sujeito a leis e politicas.

### 9.8.1 Dados pessoais tipicos neste capitulo

- nome completo;
- email;
- handle;
- foto;
- vinculo profissional;
- localizacao declarada;
- idioma e fuso aparente;
- metadados de documento;
- combinacao de identificadores.

### 9.8.2 Dados sensiveis

Cuidado reforcado com:

- saude;
- religiao;
- orientacao sexual;
- opiniao politica;
- filiacao sindical;
- origem racial ou etnica;
- biometria e genetica;
- dados de crianca ou adolescente;
- vitimas de violencia ou ameaca.

Se aparecer dado sensivel sem relacao direta com o PIR, pare, descarte e registre a decisao.

### 9.8.3 Minimizacao pratica

```text
Necessario: "o dominio exemplo.org aparece em documento publico"
Nao necessario: "nome, telefone e cidade de cada pessoa citada"
```

Pergunte antes de salvar:

1. Esse campo responde ao PIR?
2. Posso registrar apenas o dominio ou o tipo de identificador?
3. Existe risco de dano se esse campo vazar do caso?
4. Posso mascarar sem perder utilidade?
5. Qual e o prazo de retencao?

### 9.8.4 Retencao e seguranca

```yaml
retention_days: 30
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
export: "approved channels only"
deletion: "secure delete after report acceptance"
legal_hold: "when required by policy"
audit:
  - "log each access to evidence"
  - "record rationale for retained personal data"
```

---

## 9.9 Mascaramento em relatorios

Mascarar e reduzir exposicao sem destruir utilidade.

### 9.9.1 Regras basicas

- resumo executivo: mascarar por padrao;
- anexo tecnico: usar valor completo apenas se necessario e aprovado;
- log interno: registrar o minimo, com acceso restrito;
- compartilhamento externo: aplicar TLP e revisar campo por campo;
- nunca incluir endereco residencial ou telefone privado.

### 9.9.2 Exemplos de mascaramento

```text
Email corporativo:
Antes: maria.silva@exemplo.org
Depois: m***@exemplo.org

Handle institucional oficial:
Antes: @exemplo_suporte
Depois: @e***_suporte

Handle de pessoa comum:
Antes: @joao_qualquer
Depois: [handle removido]

Dominio:
Antes: secret.exemplo.org
Depois: s***.exemplo.org, quando o subdominio completo nao for necessario
```

### 9.9.3 Tabela por audiencia

| Audiencia | Email | Handle | Dominio | Observacao |
|---|---|---|---|---|
| Executivos | Mascarado | Mascarado | Completo | Foco em decisao |
| Time de seguranca | Mascarado ou completo se necessario | Completo se oficial | Completo | Acesso restrito |
| Juridico | Conforme necessidade | Conforme necessidade | Completo | Base legal documentada |
| Publico externo | Removido | Removido | Agregado | Sem dados pessoais |

### 9.9.4 Erros de mascaramento

| Erro | Correcao |
|---|---|
| Mascarar tanto que o achado perde sentido | Manter dominio ou prefixo util |
| Deixar valor completo no anexo por comodidade | Aplicar a mesma regra do resumo |
| Incluir screenshot com dados visiveis | Recortar imagem antes de anexar |
| Revelar handle em lista de distribuicao ampla | Usar TLP e destinatarios nomeados |
| Mascarar apenas no texto, nao em logs | Revisar todos os artefatos |

### 9.9.5 Modelo de frase segura

```text
"Foram observados tres enderecos corporativos no dominio exemplo.org em metadados
de documento publico. Os valores estao mascarados no resumo e o encaminhamento
foi feito ao responsavel pela publicacao."
```

---

## 9.10 Rastreabilidade de evidencias de identidade

Correlacoes duvidosas exigem ainda mais rastreabilidade do que achados tecnicos.

### 9.10.1 Registro minimo

- identificador da evidencia;
- fonte publica e URL;
- identificador observado;
- data de publicacao, se exibida;
- data de coleta e fuso;
- metodo de observacao;
- PIR associado;
- sinais de corroboracao;
- contradicoes registradas;
- decisao de mascaramento;
- hash do artefato salvo.

### 9.10.2 Exemplo de evidencia

```yaml
evidence_id: "EV-009-001"
source_type: "public official page"
url: "https://exemplo.org/contato"
identifier_observed: "support@exemplo.org"
collected_at: "2026-12-18T12:00:00Z"
method: "manual browser observation"
purpose: "PIR-1 — confirm institutional contact domain"
confidence: "high for domain"
masking: "local part masked in summary"
sha256: "to_be_filled_after_hash"
```

### 9.10.3 Diario de coleta

```markdown
# Collection Log — CASE-OSINT-ID-009

| Time (UTC) | Action | Source | Result | Evidence ID |
|---|---|---|---|---|
| 12:00 | Read contact page | exemplo.org | Domain confirmed | EV-009-001 |
| 12:10 | Read public document metadata | public PDF | Corporate email pattern | EV-009-002 |
| 12:20 | Check official profile link | platform A | Handle association | EV-009-003 |
| 12:30 | Stop | Ambiguous homonym | No correlation recorded | DEC-009-01 |
```

### 9.10.4 Decisoes e contradicoes

```markdown
# Decision Log

## DEC-009-01 — Do not correlate ambiguous handle
Date: 2026-12-18
Decision: Exclude account with same display name and no cross-link.
Reason: Common name, different language, no institutional link.
Impact: Correlation remains unconfirmed; account not mentioned in report.
```

### 9.10.5 Cadeia de custodia

```yaml
case_id: "CASE-OSINT-ID-009"
collector: "analista responsavel"
reviewer: "lider do time"
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
retention_days: 30
handling: "TLP AMBER"
```

---

## 9.11 Validacao e pivot responsavel

Pivot e usar um identificador para encontrar outro. Em identidade, pivots podem sair do escopo rapidamente.

### 9.11.1 Regra das tres perguntas

1. Origem: onde o identificador foi observado?
2. Contexto: a publicacao e institucional ou pessoal?
3. Corroboracao: fonte independente confirma o vinculo?

### 9.11.2 Pivots permitidos e vedados

| De | Para | Status | Condicao |
|---|---|---|---|
| Email corporativo | Dominio institucional | Permitido | Finalidade documentada |
| Handle oficial | Site institucional | Permitido | Link publico explicito |
| Dominio | Outros dominios da organizacao | Permitido | Escopo atualizado |
| Handle | Tentativa de login | Vedado | Fora de OSINT |
| Email | Envio de mensagem enganosa | Vedado | Phishing |
| Email | Teste de senhas | Vedado | Credential stuffing e brute force |
| Username | Perfil de pessoa particular | Restrito | So se vinculo institucional claro |
| Nome comum | Lista de pessoas | Vedado | Risco de doxxing |

### 9.11.3 Corroboracao adequada

```yaml
finding: "official support handle belongs to the organization"
primary_source: "link on official website"
secondary_source: "public institutional announcement"
contradiction_check: "no conflicting claim found"
confidence: "high"
personal_identity_inferred: false
```

### 9.11.4 Sinais de parada

- nova conta pertence a pessoa sem relacao institucional;
- aparece menor de idade;
- ha dado sensivel;
- a plataforma bloqueia a leitura;
- o requisitante pede "so mais um passo" repetidamente;
- a correlacao passa a depender de suposicao.

---

## 9.12 Caso hipotetico autorizado

### 9.12.1 Cenario

A Empresa Exemplo pediu uma revisao de exposicao de identificadores institucionais. Ha suspeita de que um perfil publico esteja usando o nome da marca para solicitar dados de clientes. O ticket `SEC-2026-209` autoriza a revisao por 15 dias, sem contato com qualquer conta.

### 9.12.2 Declaracao

```text
Objetivo: avaliar exposicao publica de identificadores corporativos e possivel uso indevido de handle oficial.
Autorizacao: SEC-2026-209.
Escopo: dominio exemplo.org, comunicados publicos, perfis explicitamente vinculados ao site oficial.
Fora de escopo: pessoas particulares, familiares, dados sensiveis, mensagens privadas, login, credenciais.
Entrega: tabela de achados, confianca, mascaramento e recomendacoes.
```

### 9.12.3 PIRs

```text
PIR-1 (Must): Which corporate email domains appear in public documents?
PIR-2 (Must): Which handles are explicitly linked to the organization?
PIR-3 (Should): Which public profiles use the brand name without an official link?
PIR-4 (Must): Which findings can be reported without exposing personal data?
```

### 9.12.4 Plano de coleta

| PIR | Fonte | Metodo | Restricao | Parada |
|---|---|---|---|---|
| PIR-1 | Documentos publicos | leitura de metadados e texto | nao baixar arquivos irrelevantes | 20 resultados revisados |
| PIR-2 | Site oficial e perfis | comparacao de links | sem interacao | todas as contas listadas |
| PIR-3 | Busca publica | nome da marca | nao coletar dados de pessoas | 10 candidatos revisados |
| PIR-4 | Evidencias | revisao de mascaramento | TLP AMBER | todos classificados |

### 9.12.5 Execucao resumida

```bash
# Example: setup for identity exposure review
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-ID-009"
mkdir -p "$CASE_DIR"/{notes,logs,evidence,reports}

printf '%s\n' 'Review public corporate identifiers without exposing people.' \
  > "$CASE_DIR/notes/objective.md"

printf '%s\n' 'No login, no credential testing, no phishing, no doxxing.' \
  > "$CASE_DIR/notes/rules.md"

printf '%s\n' 'Ambiguous handles excluded; see DEC-009-01.' \
  >> "$CASE_DIR/logs/decisions.log"
```

### 9.12.6 Achados hipoteticos

| ID | Achado | Fonte | Confianca | Tratamento |
|---|---|---|---|---|
| I-01 | Dominio institucional confirmado em pagina de contato | Site oficial | Alta | Manter |
| I-02 | Email corporativo em metadado de PDF | Documento publico | Media-alta | Mascarar e notificar |
| I-03 | Handle oficial vinculado por link | Site oficial | Alta | Manter como referencia |
| I-04 | Perfil com nome da marca sem link | Busca publica | Media | Encaminhar para validacao |
| I-05 | Conta com mesmo nome exibido | Busca publica | Baixa | Excluir por homonimia |

### 9.12.7 Relatorio final resumido

```markdown
# Identity Exposure Review — exemplo.org

## Objective
Review public corporate identifiers under SEC-2026-209.

## Method
Public pages, public documents, and public profiles explicitly linked to the
official site. No interaction, no credential use, no exploitation, no personal
dossiers.

## Findings
1. Institutional domain confirmed on contact page (high).
2. Corporate email pattern present in public PDF metadata (medium-high; masked).
3. Official handle confirmed through official site link (high).
4. One profile uses the brand name without an official link (medium).
5. One same-name account excluded as homonym (low).

## Recommendations
- Republish cleaned document if appropriate.
- Validate the unlinked profile through official reporting channels.
- Keep homonyms out of the report.

## Handling
TLP AMBER. Personal identifiers masked. Retention: 30 days.
```

### 9.12.8 Licoes do caso

- O dominio foi tratado como ativo institucional, nao como dado pessoal.
- O handle so ganhou confianca com link oficial.
- O homonimo foi descartado explicitamente.
- O mascaramento foi aplicado antes do compartilhamento.
- Nenhuma credencial foi usada ou testada.

---

## 9.13 Checklists operacionais

### 9.13.1 Antes

```text
[ ] PIRs e aprovador registrados
[ ] Identificadores oficiais definidos
[ ] Pessoas fora de escopo listadas
[ ] Regras de nao interacao aceitas
[ ] Politica de mascaramento definida
[ ] Retencao e TLP definidos
```

### 9.13.2 Durante

```text
[ ] Somente fontes publicas permitidas
[ ] Sem login, credenciais ou teste de senha
[ ] Sem mensagens enganosas
[ ] Sem burla de controle de acesso
[ ] Sinais e contradicoes registrados
[ ] Homonimos marcados
[ ] Evidencias com identificador unico
```

### 9.13.3 Depois

```text
[ ] Hash calculado
[ ] Correlacoes revisadas por par
[ ] Dados pessoais irrelevantes descartados
[ ] Mascaramento aplicado em texto, tabelas e imagens
[ ] Linguagem revisada quanto a certeza
[ ] Encaminhamento feito por canal autorizado
[ ] Retencao aplicada
```

### 9.13.4 Checklist etico final

```text
[ ] Nao fiz doxxing.
[ ] Nao monitorei pessoa alguma.
[ ] Nao usei phishing ou engenharia social.
[ ] Nao fiz credential stuffing, brute force ou bypass.
[ ] Nao expus familiares, menores ou vitimas.
[ ] Nao atribui identidade sem corroboracao.
[ ] Registrei limites e incertezas.
```

---

## 9.14 Erros comuns e limites eticos/legais

### 9.14.1 Erros tipicos

| Erro | Consequencia | Correcao |
|---|---|---|
| Mesmo nome igual a mesma pessoa | Acusacao indevida | Exigir link cruzado |
| Coletar telefone e endereco "por garantia" | Violacao de privacidade | Minimizar |
| Testar email em login | Saida total do escopo | Nunca fazer |
| Mascarar so o resumo | Vazamento pelo anexo | Revisar todos os artefatos |
| Manter captura com dados visiveis | Exposicao acidental | Recortar |
| Usar linguagem de certeza | Confianca falsa | Graduar a afirmacao |
| Perseguir homonimo | Assedio | Descartar e registrar |

### 9.14.2 Limites legais

- LGPD e GDPR tratam dados pessoais publicos.
- Assedio, stalking e vigilancia podem configurar crime.
- Phishing e uso indevido de credenciais sao ilicitos.
- Violacao de termos de servico pode gerar responsabilidade civil.
- Direitos de imagem limitam republicacao de fotos.
- Dados de menores exigem cuidado reforcado.
- Cadeia de custodia pode ser afetada por coleta sem registro.

### 9.14.3 Modelo de recusa responsavel

```text
Pedido: "Descubra o nome completo, o endereco e a familia dessa pessoa pelo username."

Resposta:
"Nao faco localizacao de pessoas, exposicao de familiares ou montagem de dossie.
Posso ajudar com identificadores institucionais publicos, dentro de escopo
autorizado, e com acoes para reduzir exposicao de colaboradores."
```

### 9.14.4 Quando escalar

- pedido de doxxing;
- dado sensivel sem relacao;
- menor de idade envolvido;
- ameaca contra pessoa;
- pedido para usar credencial ou burlar login;
- pedido para enviar mensagem enganosa;
- correlacao que pode gerar acusacao grave.

---

## 9.15 Resumo do capitulo

```text
[ ] Correlacao de identidade exige finalidade e escopo escritos.
[ ] Identidade declarada e diferente de identidade atribuida.
[ ] Email publico e pista institucional, nao credencial.
[ ] Handle so sustenta correlacao com link ou fonte oficial.
[ ] Homonimos sao regra e exigem hipoteses alternativas.
[ ] Confianca deve ser explicita por achado.
[ ] Dados pessoais publicos continuam sujeitos a privacidade.
[ ] Mascaramento vale para texto, tabelas, imagens e logs.
[ ] Evidencias precisam de origem, contexto, contradicoes e hash.
[ ] Pivots abusivos e exposicao de pessoas estao fora do manual.
```

O capitulo seguinte fecha o bloco de coleta com imagens, video e geolocalizacao, mantendo a mesma regra: verificar antes de afirmar e proteger pessoas antes de publicar.

---

## Exercicios

1. Escreva um PIR sobre dominio corporativo em documento publico e defina sua parada.

2. Explique a diferenca entre identidade declarada e identidade atribuida com dois exemplos.

3. Classifique a forca de cinco sinais de titularidade de um handle.

4. Monte um exemplo de falso positivo por homonimia e escreva duas alternativas.

5. Reescreva tres frases de certeza em linguagem proporcional.

6. Descreva como registrar um email corporativo sem expor a parte local no resumo.

7. Crie uma tabela de mascaramento para executivos, seguranca e publico externo.

8. Elabore um registro de evidencia com URL, data, finalidade, contradicoes e hash.

9. Liste quatro pivots permitidos e quatro vedados neste capitulo.

10. Escreva uma recusa responsavel para pedido de localizacao de pessoa pelo username.

---

## Referencias

- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- NIST SP 800-63, Digital Identity Guidelines.
- FIRST, Traffic Light Protocol (TLP).
- ENISA Threat Intelligence and data protection guidance.
- LGPD — Lei 13.709/2018.
- GDPR — Regulation (EU) 2016/679.
- OWASP guidance on phishing prevention and credential protection.
- MITRE ATT&CK Reconnaissance tactics, para contexto defensivo.
- Platform identity and verification documentation, quando aplicavel ao caso.
- RFC 5322, Internet Message Format, para contexto de enderecos de email.
