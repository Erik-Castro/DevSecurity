---
layout: default
title: "08-socmint-redes-sociais"
---

# Capitulo 8 — SOCMINT e Redes Sociais

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Definir SOCMINT como subconjunto de OSINT com limites proprios.
- Distinguir perfil publico de dado privado mesmo dentro de uma conta aberta.
- Coletar posts publicos com registracao minima e contexto temporal.
- Verificar conteudo e autoria sem supervalorizar uma unica fonte.
- Reconhecer vieses que distorcem analise de redes sociais.
- Aplicar minimizacao e mascaramento a dados pessoais encontrados.
- Nao interagir com alvos, nao seguir, nao curtir e nao enviar mensagens.
- Respeitar limites da plataforma, termos de servico e sinais de bloqueio.
- Registrar evidencias sociais com rastreabilidade e hash.
- Definir prazos, janelas de observacao e criterios de parada.
- Encaminhar achados por canais oficiais de denuncia responsavel.
- Produzir relatorio util sem vigilancia, doxxing ou exposicao de pessoas.

---

## 8.1 O que e SOCMINT etico

SOCMINT (Social Media Intelligence) e a parte de OSINT que trabalha com informacao publicamente disponivel em plataformas sociais. Ela segue as mesmas regras do capitulo 1, com uma exigencia adicional: o risco de dano a pessoas e maior.

### 8.1.1 Definicao operacional

SOCMINT etico e:

```text
Observar conteudo que o proprio usuario ou a plataforma tornou publico,
com finalidade legitima documentada, sem interagir com o autor, sem burlar
controles e sem expor a pessoa em relatorio.
```

SOCMINT etico nao e:

```text
Seguir pessoa, monitorar rotina, acessar mensagens privadas, criar perfil falso
para aproximacao, insistir em resposta, reconstruir vida pessoal ou publicar
endereco e localizacao de alguem.
```

### 8.1.2 Publico nao significa livre de consequencias

Um post publico pode ter sido escrito em outro contexto, para outra audiencia ou em outra epoca. A visibilidade tecnica nao apaga expectativa de privacidade, leis de protecao de dados ou regras da plataforma.

| Situacao | Observacao | Conduta correta |
|---|---|---|
| Post publico antigo | Pode nao refletir opiniao atual | Registrar data e nao generalizar |
| Perfil publico de pessoa comum | Alta sensibilidade ao erro | Coletar o minimo ou nao coletar |
| Perfil institucional oficial | Finalidade publica clara | Usar como fonte primaria |
| Conteudo de terceiro republicado | Autoria duvidosa | Corroborar antes de atribuir |
| Comentario em grupo publico | Contexto pode ser privado para membros | Verificar visibilidade real |

### 8.1.3 Casos de uso defensivos

| Caso de uso | Pergunta tipica | Beneficio |
|---|---|---|
| Protecao de marca | Existe perfil que se passa por organizacao? | Apoio a acao de takedown |
| Resposta a incidente | Alguma conta publica anunciou algo relevante? | Contexto temporal |
| Antifraude | Um anuncio publico usa nossos dados? | Bloqueio e notificacao |
| Verificacao jornalistica | Esta foto foi publicada antes em outro contexto? | Reducao de desinformacao |
| Due diligence autorizada | Ha informacao publica relevante sobre empresa? | Decisao informada |
| Conscientizacao | Existe exposicao publica de colaboradores? | Orientacao de privacidade |

Note que nenhum desses casos envolve vigiar uma pessoa por curiosidade ou perseguir alguem.

---

## 8.2 Escopo, autorizacao e regra de nao interacao

Antes de abrir qualquer perfil, escreva o que sera feito e o que nunca sera feito.

### 8.2.1 Declaracao minima de escopo

```yaml
case_id: "CASE-OSINT-SOC-008"
objective: "Identify public profiles and posts impersonating the brand for authorized takedown"
authorized_by: "brand protection ticket BRD-2026-088"
scope:
  platforms:
    - "public web profiles on selected platforms"
  identifiers:
    - "official brand name"
    - "official logo description"
  time_window: "last 90 days"
out_of_scope:
  - "private messages"
  - "friend-only posts"
  - "accounts of private individuals unrelated to impersonation"
  - "interaction with any profile"
rules:
  - "do not follow, like, comment, message, or tag"
  - "do not create fake accounts"
  - "do not bypass platform controls"
  - "do not collect sensitive personal data"
privacy:
  - "mask handles in executive summary unless officially confirmed"
stop_conditions:
  - "sensitive personal data found"
  - "target appears to be a minor"
  - "platform rate limit reached"
```

### 8.2.2 Regra de ouro da nao interacao

```text
[ ] Observar e ler: permitido.
[ ] Seguir, curtir, comentar, compartilhar ou marcar: nao fazer.
[ ] Enviar mensagem direta: nao fazer.
[ ] Criar perfil falso para aproximacao: nao fazer.
[ ] Insistir em resposta apos bloqueio da plataforma: nao fazer.
[ ] Transformar observacao em assedio: nunca.
```

### 8.2.3 Criterios de parada

Pare a coleta quando:

- o PIR principal estiver respondido;
- a janela temporal definida tiver sido percorrida;
- a plataforma sinalizar excesso de requisicoes;
- aparecer dado sensivel de pessoa sem relacao com o caso;
- houver indicio de menor de idade envolvido;
- o pedido mudar para "descubra tudo sobre fulano".

### 8.2.4 Checklist pre-coleta

```text
[ ] Finalidade legitima escrita
[ ] Aprovador identificado
[ ] Plataformas listadas
[ ] Identificadores oficiais definidos
[ ] Janela temporal definida
[ ] Regra de nao interacao aceita
[ ] Campos proibidos listados
[ ] Plano de mascaramento definido
[ ] TLP definido
```

---

## 8.3 Perfis publicos: o que registrar e o que ignorar

Perfil publico e uma vitrine limitada. Registre o que responde ao PIR e ignore o resto.

### 8.3.1 Campos uteis

- nome exibido;
- identificador publico (handle);
- descricao publica;
- link oficial externo;
- indicador de conta verificada, quando a plataforma oferece;
- data de criacao, se exibida publicamente;
- quantidade de seguidores, se relevante ao caso;
- vinculo explicito com organizacao, quando declarado pelo proprio perfil.

### 8.3.2 Campos que devem ser ignorados

- localidade detalhada de pessoa comum;
- nome de escola, familiares e rotina;
- foto de perfil quando nao for necessaria;
- lista de seguidores em casos envolvendo pessoas privadas;
- qualquer dado sensivel;
- mensagens privadas, mesmo que vistas por engano;
- informacao obtida por conta falsa ou terceiro.

### 8.3.3 Tabela de campos e risco

| Campo | Utilidade | Risco | Regra |
|---|---|---|---|
| Handle publico | Correlacao cautelosa | Homonimos | Registrar como observacao |
| Nome exibido | Contexto | Nao e prova de identidade | Nao atribuir sem corroboracao |
| Bio publica | Declaracao de vinculo | Pode ser copiada | Registrar com data |
| Link externo | Direcionamento | Pode ser malicioso | Nao clicar em link suspeito |
| Foto de perfil | Comparacao visual | Uso indevido de imagem | Evitar salvar |
| Localizacao declarada | Contexto geral | Doxxing e vigilancia | So em caso institucional e agregado |
| Seguidores | Alcance | Coleta excessiva | So quando relevante |

### 8.3.4 Homonimos e contas parecidas

Nomes repetidos sao regra, nao excecao. Antes de relacionar duas contas:

```text
[ ] O handle e identico ou muito proximo?
[ ] A bio declara o mesmo vinculo institucional?
[ ] Ha link cruzado entre as contas?
[ ] As fotos e linguas sao compativeis?
[ ] Existe contradicao relevante?
[ ] A titularidade foi confirmada por fonte oficial?
```

Se a resposta final for "nao", escreva "possivel associacao, nao confirmada" e siga em frente.

### 8.3.5 Registro de perfil institucional

```yaml
evidence_id: "EV-008-001"
source_type: "public social profile"
platform: "platform A"
handle: "@brandoficial"
display_name: "Marca Exemplo Oficial"
declared_link: "https://exemplo.org"
collected_at: "2026-12-18T11:00:00Z"
purpose: "verify official impersonation indicator"
confidence: "medium-high"
notes: "No interaction. No private data collected."
```

---

## 8.4 Posts publicos e contexto temporal

Posts efemeros e mudancas rapidas tornam o registro cronologico uma parte central do trabalho.

### 8.4.1 Coleta minima de um post

Registre:

- plataforma;
- handle publico do autor;
- data e hora exibidas, com fuso quando disponivel;
- texto relevante, recortado ao necessario;
- URL publica do post;
- tipo de evidencia (captura, export, texto);
- finalidade ligada ao PIR.

Nao registre:

- comentarios de terceiros sem relacao;
- dados de pessoas que apenas comentaram;
- informacao de localizacao fina;
- conteudo privado obtido por engano.

### 8.4.2 Fuso horario e normalizacao

```text
Post exibido: 2026-12-18 21:40 (UTC-3)
Registro UTC: 2026-12-19T00:40:00Z
```

Sempre escreva o fuso usado. Duas linhas do tempo podem parecer contraditorias apenas por fuso diferente.

```bash
# Example: normalize a timestamp for the evidence log
date -d "2026-12-18 21:40 -0300" -u '+%Y-%m-%dT%H:%M:%SZ'
```

### 8.4.3 Evidencia efemera

Conteudo que pode desaparecer:

- stories;
- transmissoes ao vivo;
- posts apagados rapidamente;
- comentarios removidos;
- estados temporarios.

Conduta:

```text
1. Capturar apenas o necessario.
2. Registrar timestamp da captura.
3. Calcular hash do arquivo salvo.
4. Anotar que o conteudo pode nao estar mais disponivel.
5. Nao republicar conteudo sensivel de pessoa comum.
```

### 8.4.4 Tabela de contexto

| Elemento | Pergunta | Exemplo de registro |
|---|---|---|
| Publicacao | Quando foi publicado? | `2026-12-19T00:40:00Z` |
| Captura | Quando foi visto? | `2026-12-19T01:10:00Z` |
| Visibilidade | Era publico? | Sim, sem login |
| Audiencia | Para quem parecia voltado? | Clientes da marca |
| Estabilidade | Ainda existe? | Sim / removido |

### 8.4.5 Exemplo de narrativa neutra

```text
Errado: "O usuario atacou a empresa em postagem ontem a noite."
Certo: "Foi observado post publico em 2026-12-19T00:40Z com critica a atendimento. Autoria e contexto ainda nao corroborados."
```

---

## 8.5 Verificacao de conteudo e autoria

Verificacao e o que separa SOCMINT de coleta de fofoca digital.

### 8.5.1 Regra das tres perguntas

1. **Origem**: quem publicou e em qual plataforma?
2. **Contexto**: quando, para quem e com que finalidade aparente?
3. **Corroboracao**: outra fonte independente confirma o mesmo fato?

### 8.5.2 Corroboracao adequada

| Afirmacao | Fonte 1 | Fonte 2 | Confianca |
|---|---|---|---|
| Perfil oficial existe | Perfil na plataforma | Link no site institucional | Alta |
| Post anuncia nova campanha | Post publico | Comunicado no site oficial | Alta |
| Foto mostra evento antigo | Post atual | Publicacao anterior datada | Media-alta |
| Conta supostamente oficial | Nome parecido | Nenhum link oficial | Baixa |

### 8.5.3 Sinais de manipulacao

Observe sem acusar:

- texto copiado de outra conta;
- link que leva a dominio diferente do declarado;
- alteracao recente de nome e bio;
- padrao de publicacao inorganico;
- contradicao entre bio e conteudo publico;
- imagens reutilizadas de contexto anterior.

### 8.5.4 Matriz de confianca para SOCMINT

```yaml
finding: "profile claims official brand identity"
source_quality: "B"
corroboration:
  - "link from official website"
  - "consistent posting history"
freshness: "2026-12-18"
confidence: "high for claim, medium for authenticity of all posts"
notes: "No interaction performed; handle masked in summary."
```

### 8.5.5 Nivel de linguagem

| Evite | Prefira |
|---|---|
| "Essa pessoa e o autor" | "O handle aparece como autor da publicacao" |
| "E conta falsa" | "Ha indicios de impersonacao; pendente de validacao" |
| "Ela mora na cidade X" | "A bio declara cidade X; nao corroborada" |
| "Vazou" | "Conteudo publico foi observado em data especifica" |

---

## 8.6 Vieses em SOCMINT

Redes sociais amplificam vieses porque misturam opiniao pessoal, humor, marketing e contexto compartilhado.

### 8.6.1 Vieses comuns

| Vies | Como aparece | Mitigacao |
|---|---|---|
| Confirmacao | So buscar posts que apoiam a hipotese | Registrar hipotese alternativa |
| Ancoragem | Primeiro perfil encontrado vira "o" perfil | Comparar com fontes oficiais |
| Disponibilidade | Post recente pesa mais que registro antigo | Usar janela temporal definida |
| Atribuicao | Mesmo nome = mesma pessoa | Exigir link cruzado |
| Espelho | Interpretar piada como afirmacao literal | Considerar contexto cultural |
| Algoritmo | Ver apenas o que a plataforma mostra | Declarar limitacao no relatorio |
| Volume | Muitos posts parecerem consenso | Contar fontes, nao repeticoes |

### 8.6.2 Exemplo de falso positivo

```text
Handle encontrado: "marca_exemplo_suporte"
Plataformas: A e B

Conclusao apressada (errada):
"As duas contas pertencem ao mesmo time e falam pela empresa."

Avaliacao correta:
- Nome generico.
- Apenas uma tem link no site oficial.
- A outra publica conteudo de terceiro.
- Sem link cruzado entre as contas.

Confianca de mesma titularidade: baixa. Acao: tratar como conta separada
ate confirmacao pelo responsavel da marca.
```

### 8.6.3 Checklist anti-vies

```text
[ ] Escrevi a hipotese principal
[ ] Escrevi uma hipotese alternativa
[ ] Procurei evidencia que contradiz a hipotese
[ ] Separei fato, inferencia e interpretacao
[ ] Registrei a limitacao da plataforma
[ ] Marquei confianca por achado
[ ] Pedi revisao de outro analista quando possivel
```

---

## 8.7 Privacidade, minimizacao e dados sensiveis

Mesmo quando o dado e publico, o tratamento posterior continua sujeito a regras de privacidade.

### 8.7.1 Dados pessoais em redes sociais

- nome e handle;
- foto;
- texto publico;
- localizacao declarada;
- vinculos profissionais;
- idioma e fuso aparente;
- metadados de postagem;
- relacoes explicitadas publicamente.

Cada um desses campos so deve ser registrado se responder a um PIR.

### 8.7.2 Dados sensiveis

Cuidado redobrado com:

- saude;
- religiao;
- orientacao sexual;
- opiniao politica;
- filiacao sindical;
- origem racial ou etnica;
- dados geneticos ou biometricos;
- informacao sobre crianca ou adolescente.

Regra pratica:

```text
Se o dado sensivel nao e essencial ao PIR, nao colete.
Se foi coletado por engano, descarte e registre a decisao.
Se for essencial, escale para juridico/privacidade antes de usar.
```

### 8.7.3 Regra de nao monitorar pessoas

Este capitulo nao apoia:

- acompanhar rotina de individuo;
- monitorar deslocamentos;
- seguir atualizacoes de uma pessoa ao longo de dias;
- montar dossie pessoal;
- combinar perfis para expor alguem;
- compartilhar localizacao ou endereco.

Se o caso exigir alguma dessas acoes, ele esta fora do escopo deste manual.

### 8.7.4 Retencao e mascaramento

```yaml
retention_days: 30
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
fields_allowed:
  - "official handles"
  - "public post text relevant to PIR"
fields_prohibited:
  - "personal address"
  - "private phone"
  - "sensitive data"
masking:
  executive_summary: "handle partially masked unless officially confirmed"
  technical_annex: "handle full only when required and approved"
deletion: "secure delete after report acceptance"
```

Exemplo de mascaramento:

```text
Antes: @marcia_exemplo_oficial
Depois: @m***_exemplo_oficial
```

---

## 8.8 Limites da plataforma e coleta responsavel

Respeitar a plataforma e parte da etica e da qualidade da evidencia.

### 8.8.1 Termos de servico

Antes de coletar, verifique:

- se a conta e necessaria para ver o conteudo;
- se o uso pretendido e permitido;
- se ha restricao de automacao;
- se ha regra especifica para dados de terceiros;
- se a finalidade e compativel com a politica interna.

Violar termos pode gerar consequencia contratual e civil, independentemente da natureza publica do dado.

### 8.8.2 Sinais de bloqueio e limites

| Sinal | Interpretacao | Acao |
|---|---|---|
| HTTP 429 | Excesso de requisicoes | Parar imediatamente |
| HTTP 403 | Acesso recusado | Nao tentar contornar |
| Desafio de verificacao | Plataforma pedindo confirmacao | Nao burlar; parar |
| Login obrigatorio | Conteudo nao e publico | Sair; nao usar conta falsa |
| Aviso de automacao | Uso fora da politica | Interromper e registrar |

### 8.8.3 Nao fazer

```text
Nao criar conta falsa para "so dar uma olhada".
Nao usar credencial de terceiro.
Nao burlar CAPTCHA ou qualquer desafio.
Nao automatizar em volume para driblar limite.
Nao insistir apos aviso da plataforma.
Nao transformar bloqueio em desafio pessoal.
```

### 8.8.4 Exemplo de conduta correta

```text
Situacao: ao consultar perfil publico, a plataforma exibiu desafio de verificacao.

Acao correta:
1. Parar a coleta naquela fonte.
2. Registrar o evento no log com data.
3. Usar outra fonte publica permitida, se houver.
4. Reduzir o PIR se necessario.
5. Reportar limitacao no relatorio.

Acao incorreta:
Contornar o desafio, trocar de identidade ou insistir em repetidas tentativas.
```

### 8.8.5 Deadlines e janela de observacao

Prazos protegem pessoas e melhoram o resultado.

```yaml
case_window:
  start: "2026-11-19"
  end: "2026-12-18"
checkpoint: "2026-12-12"
deliverable: "2026-12-18"
rules:
  - "no daily monitoring after deliverable"
  - "no follow-up on private individuals"
  - "new findings require scope update"
```

---

## 8.9 Rastreabilidade de evidencias sociais

Evidencia social e fragile: muda, desaparece e pode ser mal interpretada.

### 8.9.1 Registro minimo

- identificador unico;
- plataforma;
- handle ou conta publica;
- URL publica;
- data de publicacao exibida;
- data de captura;
- fuso horario;
- metodo de observacao;
- finalidade e PIR associado;
- limitacoes conhecidas;
- hash do arquivo salvo.

### 8.9.2 Exemplo de evidencia

```yaml
evidence_id: "EV-008-002"
source_type: "public social post"
platform: "platform A"
author_handle: "@brandoficial"
url: "https://platform-a.example/public/post/12345"
posted_at_display: "2026-12-18 21:40 UTC-3"
collected_at: "2026-12-19T01:10:00Z"
method: "manual browser observation"
purpose: "PIR-2 — verify public claim about campaign"
confidence: "medium"
notes: "No interaction. Comments from third parties excluded."
sha256: "to_be_filled_after_hash"
```

### 8.9.3 Captura e integridade

```bash
# Example: organize captures and calculate hashes
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-SOC-008"
mkdir -p "$CASE_DIR"/{notes,logs,evidence,reports}

# After saving approved captures in evidence/
sha256sum "$CASE_DIR"/evidence/* > "$CASE_DIR/evidence/evidence.sha256"

# Verify later
sha256sum -c "$CASE_DIR/evidence/evidence.sha256"
```

Capturas nao substituem descricao. Escreva sempre o que foi recortado e por que.

### 8.9.4 Diario de coleta

```markdown
# Collection Log — CASE-OSINT-SOC-008

| Time (UTC) | Action | Source | Result | Evidence ID |
|---|---|---|---|---|
| 11:00 | View official profile | Platform A | Link to official site | EV-008-001 |
| 11:10 | Read public post | Platform A | Campaign claim | EV-008-002 |
| 11:20 | Check official site | exemplo.org | Matching notice | EV-008-003 |
| 11:25 | Stop | Platform B | Verification challenge | DEC-008-02 |
```

### 8.9.5 Cadeia de custodia simplificada

```yaml
case_id: "CASE-OSINT-SOC-008"
collector: "analista responsavel"
reviewer: "lider do time"
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
retention_days: 30
legal_hold: "if required by policy"
handling: "TLP AMBER"
```

---

## 8.10 Denuncia responsavel e canais oficiais

Quando o achado envolve impersonacao, fraude ou risco a pessoas, a acao correta e encaminhar, nao confrontar.

### 8.10.1 Quando denunciar

- perfil que usa identidade oficial sem autorizacao;
- link publico que solicita dados de clientes;
- conteudo que induz erro sobre comunicacao oficial;
- ameaca credible contra pessoa ou organizacao;
- exploracao de menor de idade;
- material ilicito identificado por acaso.

### 8.10.2 O que nao fazer

```text
Nao confrontar o autor.
Nao enviar mensagem pedindo explicacao.
Nao ameacar denuncia em troca de resposta.
Nao publicar o handle em canal publico.
Nao estimular outras pessoas a denunciar em massa.
Nao usar denuncia como forma de pressao pessoal.
```

### 8.10.3 Modelo de notificacao interna

```markdown
Subject: Possible impersonation profile — CASE-OSINT-SOC-008

Team: Brand Protection

Summary:
A public profile uses the official brand name and logo description without an
official link. One post points to a domain outside the organization.

Evidence:
EV-008-001 (profile), EV-008-002 (public post), EV-008-004 (domain comparison).

Confidence:
Medium-high for the profile claim; the ownership of the external domain remains
unconfirmed.

Recommended action:
Review through the platform's official reporting channel and legal process.
Do not contact the account directly.

Handling:
TLP AMBER. Handle masked in the executive summary. No sensitive data collected.
```

### 8.10.4 Prazo e acompanhamento

```text
1. Registrar a data da notificacao.
2. Definir prazo interno de resposta.
3. Verificar apenas o necessario apos a acao da plataforma.
4. Registrar resultado: removido, mantido ou indisponivel.
5. Arquivar com politica de retencao.
```

### 8.10.5 Denuncia de conteudo ilicito

Se houver indicio de crime ou risco imediato a vida:

- nao investigar por conta propria;
- nao baixar ou redistribuir material ilicito;
- acionar canal oficial da plataforma e autoridades competentes;
- documentar o minimo necessario;
- preservar evidencia apenas se houver base legal e orientacao.

---

## 8.11 Prazos, janelas e criterios de conclusao

SOCMINT sem prazo tende a virar monitoramento permanente, o que e eticamente problematico.

### 8.11.1 Definir janela antes de comecar

```text
Pergunta: quais posts publicos, dentro dos ultimos 90 dias, mencionam a marca oficial?
Janela: 2026-09-19 a 2026-12-18.
Fora da janela: nao coletar, salvo evidencia historica essencial e autorizada.
Revisao: apenas no ponto de verificacao definido.
```

### 8.11.2 Exemplo de timeline

```text
2026-09-19  Inicio da janela
2026-11-19  Coleta inicial
2026-12-12  Checkpoint de revisao
2026-12-18  Entrega do relatorio
2026-12-19  Encerramento da coleta
```

### 8.11.3 Criterios de conclusao por PIR

| PIR | Conclusao quando |
|---|---|
| Perfis oficiais | Plataformas priorizadas revisadas e links confirmados |
| Posts relevantes | Janela percorrida e duplicatas removidas |
| Impersonacao | Candidatos classificados com confianca |
| Encaminhamento | Notificacao registrada com prazo |

### 8.11.4 Regra do valor decrescente

Depois que as fontes oficiais foram verificadas, cada hora adicional tende a acrescentar pouco. Pare se:

- nao ha novo achado relevante;
- a plataforma comeca a limitar;
- a analise passa a girar em torno de pessoas comuns;
- o risco de vies aumenta.

---

## 8.12 Caso hipotetico autorizado

### 8.12.1 Cenario

A Empresa Exemplo recebeu relatos de que existe um perfil publico usando seu nome e logotipo para anunciar suporte falso. A equipe de protecao de marca autorizou uma verificacao defensiva por 10 dias. Nao ha autorizacao para contato com o perfil.

### 8.12.2 Declaracao

```text
Objetivo: verificar se ha perfil publico que se apresenta como suporte oficial da marca.
Autorizacao: BRD-2026-088.
Escopo: perfis publicos e posts publicos nas plataformas A e B, ultimos 90 dias.
Fora de escopo: mensagens privadas, pessoas comuns, dados sensiveis, interacao com perfis.
Saida: tabela de achados, confianca, evidencias e recomendacao de denuncia oficial.
```

### 8.12.3 PIRs

```text
PIR-1 (Must): Which public profiles use the official brand name?
PIR-2 (Must): Which of them link to official or unofficial domains?
PIR-3 (Should): Which public posts advertise support services in the window?
PIR-4 (Must): Which findings justify official platform reporting?
```

### 8.12.4 Plano de coleta

| PIR | Fonte | Metodo | Restricao | Parada |
|---|---|---|---|---|
| PIR-1 | Plataformas A e B | observacao manual | sem seguir ou comentar | 15 perfis revisados |
| PIR-2 | Bio e posts publicos | leitura de links | sem clicar em link suspeito | dominios listados |
| PIR-3 | Posts na janela | leitura e captura minima | sem comentarios de terceiros | janela percorrida |
| PIR-4 | Evidencias | matriz de confianca | revisao por par | todos classificados |

### 8.12.5 Execucao resumida

```bash
# Example: case setup for a SOCMINT review
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-SOC-008"
mkdir -p "$CASE_DIR"/{notes,logs,evidence,reports}

printf '%s\n' 'Verify possible brand impersonation without interaction.' \
  > "$CASE_DIR/notes/objective.md"

printf '%s\n' 'No follow, like, comment, message, fake account, or bypass.' \
  > "$CASE_DIR/notes/rules.md"

printf '%s\n' 'Platform B returned a verification challenge; collection stopped there.' \
  >> "$CASE_DIR/logs/collection.log"
```

### 8.12.6 Achados hipoteticos

| ID | Achado | Fonte | Confianca | Acao |
|---|---|---|---|---|
| S-01 | Perfil oficial com link para site institucional | Plataforma A | Alta | Manter como referencia |
| S-02 | Perfil com nome da marca sem link oficial | Plataforma A | Media | Avaliar denuncia |
| S-03 | Post publico anuncia suporte via dominio externo | Plataforma A | Media-alta | Comparar dominio |
| S-04 | Plataforma B bloqueou leitura com desafio | Plataforma B | Alta | Registrar limitacao |

### 8.12.7 Relatorio resumido

```markdown
# SOCMINT Review — Brand Exemplo

## Objective
Check public profiles and posts for possible brand impersonation under BRD-2026-088.

## Method
Manual observation of public profiles and posts. No interaction, fake account,
private data collection, or bypass of platform controls.

## Findings
1. Official profile confirmed through link on institutional site (high).
2. One profile uses the brand name without an official link (medium).
3. One public post points to an external domain (medium-high for the claim).
4. Platform B could not be fully reviewed due to a verification challenge (high for limitation).

## Recommendations
- Report the suspicious profile through the official channel.
- Compare the external domain with the asset inventory.
- Record the platform limitation and avoid further attempts.

## Handling
TLP AMBER. Handles masked in summary. Retention: 30 days. No personal data retained.
```

### 8.12.8 Licoes do caso

- Nao interagir facilitou a docilidade do caso e protegeu o analista.
- O bloqueio da plataforma foi tratado como limite, nao como obstaculo a vencer.
- Confianca foi atribuida por achado.
- Pessoas comuns foram excluidas da coleta.
- O encaminhamento usou canal oficial.

---

## 8.13 Checklists operacionais

### 8.13.1 Antes

```text
[ ] Objetivo e aprovador registrados
[ ] Plataformas e janela definidas
[ ] Identificadores oficiais listados
[ ] Regra de nao interacao aceita
[ ] Campos proibidos definidos
[ ] Mascaramento definido
[ ] Ambiente isolado conforme capitulo 3
```

### 8.13.2 Durante

```text
[ ] Somente conteudo publico
[ ] Sem seguir, curtir, comentar ou mensagear
[ ] Sem conta falsa
[ ] Sem captura de dados sensiveis
[ ] Timestamp e fuso registrados
[ ] Parada em sinal de bloqueio
[ ] Evidencia com identificador unico
```

### 8.13.3 Depois

```text
[ ] Hash calculado
[ ] Duplicatas removidas
[ ] Homonimos revisitados
[ ] Confianca atribuida
[ ] Dados irrelevantes descartados
[ ] Relatorio revisado quanto a linguagem
[ ] Denuncia feita por canal oficial, se cabivel
[ ] Retencao aplicada
```

### 8.13.4 Checklist etico final

```text
[ ] Nao interagi com nenhum alvo.
[ ] Nao usei identidade falsa.
[ ] Nao burlei limites da plataforma.
[ ] Nao coletei mensagens privadas.
[ ] Nao montei dossie de pessoa.
[ ] Nao expus localizacao ou dados sensiveis.
[ ] Documentei limitacoes e incertezas.
```

---

## 8.14 Erros comuns e limites eticos/legais

### 8.14.1 Erros tipicos

| Erro | Consequencia | Correcao |
|---|---|---|
| Seguir perfil "so para ver" | Interacao e rastro | Nao interagir |
| Assumir que mesmo nome e mesma pessoa | Falso positivo | Exigir link cruzado |
| Coletar comentarios de terceiros | Sobrecoleta | Recortar ao necessario |
| Ignorar fuso horario | Timeline errada | Normalizar com UTC |
| Insistir apos bloqueio | Violacao de limite | Parar e registrar |
| Publicar handle no relatorio amplo | Exposicao indevida | Mascarar |
| Transformar observacao em rotina | Vigilancia | Respeitar janela e parada |

### 8.14.2 Limites legais e de privacidade

- LGPD e GDPR aplicam-se a dados pessoais publicos.
- Termos de servico podem restringir coleta e automacao.
- Assedio e stalking podem configurar crime independentemente da origem publica.
- Direitos de imagem e conteudo podem limitar republicacao.
- Dados de menores exigem cuidado reforcado.
- Denuncia formal pode exigir base legal e registro interno.

### 8.14.3 Modelo de recusa responsavel

```text
Pedido: "Acompanhe a vida dessa pessoa nas redes e me diga onde ela esta hoje."

Resposta:
"Nao faco monitoramento de pessoas, localizacao ou rotina. Posso ajudar apenas
com informacao institucional publica e relevante, dentro de escopo autorizado,
e com recomendacoes para reduzir exposicao."
```

### 8.14.4 Quando parar e escalar

- aparece menor de idade;
- ha ameaca ou risco a vida;
- o pedido muda para vigilancia;
- a plataforma bloqueia e o requisitante pede para contornar;
- surgem dados sensiveis sem relacao;
- ha pedido de confronto com o autor do conteudo.

---

## 8.15 Resumo do capitulo

```text
[ ] SOCMINT e OSINT aplicada a plataformas sociais, com risco maior a pessoas.
[ ] Publico nao autoriza interacao, vigilancia ou exposicao.
[ ] Registre apenas campos que respondem ao PIR.
[ ] Posts exigem data, fuso e contexto de visibilidade.
[ ] Verificacao depende de corroboracao independente.
[ ] Vieses e homonimos exigem hipoteses alternativas.
[ ] Dados sensiveis nao entram no caso sem necessidade e aprovacao.
[ ] Limites da plataforma sao limites do trabalho.
[ ] Evidencias sociais precisam de log, hash e cadeia de custodia.
[ ] Denuncia responsavel acontece por canal oficial, sem confronto.
```

O proximo capitulo trata de identidade, email e usernames com a mesma postura: correlacao cautelosa, homonimos, confianca explicitada e mascaramento em relatorios.

---

## Exercicios

1. Escreva um PIR sobre perfil institucional e outro sobre posts publicos. Defina parada para cada um.

2. Liste cinco campos que devem ser ignorados em perfil de pessoa comum.

3. Explique por que nao seguir, curtir ou comentar faz parte do metodo, nao apenas da etiqueta.

4. Normalize para UTC um post exibido as 23:15 em UTC-3 e registre o fuso usado.

5. Monte uma tabela de confianca para tres contas com o mesmo nome e fontes diferentes.

6. Descreva uma situacao de bloqueio da plataforma e a acao correta em quatro passos.

7. Elabore um registro de evidencia para post publico com URL, datas, finalidade e hash.

8. Escreva uma recusa responsavel para pedido de monitoramento de rotina de pessoa.

9. Redija uma notificacao interna sobre possivel impersonacao sem expor handle completo.

10. Defina janela temporal, checkpoint e criterios de conclusao para um caso de 10 dias.

---

## Referencias

- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- FIRST, Traffic Light Protocol (TLP).
- ENISA Threat Intelligence and data protection guidance.
- LGPD — Lei 13.709/2018.
- GDPR — Regulation (EU) 2016/679.
- Platform terms and transparency reports, quando aplicaveis ao caso.
- OWASP guidance on social engineering and information disclosure prevention.
- MITRE ATT&CK Reconnaissance tactics, para contexto defensivo.
- Jornalismo de verificacao: praticas de checagem de conteudo publico.
- NIST SP 800-63, digital identity guidelines, para contexto de identificadores.
