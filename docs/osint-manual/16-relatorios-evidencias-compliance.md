---
layout: default
title: "16-relatorios-evidencias-compliance"
---

# Capitulo 16 — Relatorios, Evidencias e Compliance

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Explicar por que relatorio e cadeia de custodia sao parte do trabalho de OSINT, nao um anexo opcional.
- Registrar evidencias com identificador unico, origem, metodo, hash e timestamp rastreaveis.
- Montar uma estrutura de caso que resista a revisao interna, auditoria e contestacao.
- Atribuir e comunicar niveis de confianca sem exagerar ou subestimar o achado.
- Aplicar TLP e regras de compartilhamento de forma consistente.
- Redigir relatorios executivos e tecnicos com estrutura, linguagem precisa e recomendacoes acionaveis.
- Diferenciar dados, evidencias, indicadores e conclusoes em um documento.
- Aplicar nocoes de LGPD e GDPR a coleta, armazenamento, anonimizacao e descarte de dados.
- Definir politica de retencao, excecoes e descarte seguro.
- Revisar um relatorio com checklist tecnico, juridico e de privacidade.
- Medir qualidade de relatorio com metricas uteis e evitar metricas enganosas.
- Entregar o produto com controle de acesso, integridade e registro de aceite.

---

## 16.1 Por que relatorio e evidencia fazem parte da investigacao

Uma investigacao OSINT so existe para alguem. O analista pode ter feito o trabalho mais elegante do mundo, mas se o resultado nao for entregue de forma clara, rastreavel e responsavel, o esforco se perde.

O relatorio e o ponto em que a investigacao se torna util. A evidencia e o que sustenta o relatorio quando alguem pergunta "como voce sabe?".

### 16.1.1 O produto final e a decisao, nao o dado

Requisitantes nao contratam analistas para receber listas. Eles contratam para tomar decisoes:

- bloquear ou nao um dominio;
- notificar ou nao um fornecedor;
- abrir ou nao um processo interno;
- corrigir ou nao uma politica de privacidade;
- publicar ou nao uma verificacao jornalistica;
- escalar ou nao um incidente.

O relatorio deve responder a pergunta que motivou o trabalho. Tudo o que nao ajuda nessa resposta e ruido, mesmo que tecnicamente interessante.

```text
Errado: "Coletamos 4.312 subdominios, 1.190 certificados e 88 perfis."
Certo:  "Tres hostnames publicos nao estavam no inventario e exigem validacao.
         Dois apresentam certificado ativo. Recomenda-se inclusao no inventario
         e revisao do dono do ativo em ate 5 dias uteis."
```

### 16.1.2 Tres camadas: dado, evidencia, relatorio

| Camada | O que e | Como aparece | Risco principal |
|---|---|---|---|
| Dado | Fato bruto coletado | Linha de JSON, screenshot, resposta DNS | Sem contexto, pode ser erroneo |
| Evidencia | Dado com origem, metodo e integridade registrados | Registro `EV-0007` com hash e timestamp | Pode perder valor se nao for rastreavel |
| Relatorio | Evidencia interpretada para apoiar decisao | Achado + confianca + recomendacao | Pode exagerar conclusao ou vazar informacao |

Um erro comum e pular a camada do meio: o analista salva o dado, escreve a conclusao e nao consegue reconstruir o caminho depois.

### 16.1.3 Principios do relatorio responsavel

Todo relatorio OSINT defensivo deve seguir sete principios:

1. **Rastreabilidade**: cada afirmacao relevante aponta para uma evidencia.
2. **Proporcionalidade**: o relatorio contem o necessario para a decisao, nao todo o dado coletado.
3. **Precisao**: a linguagem distingue observacao, inferencia e opiniao.
4. **Confiança explicita**: o leitor sabe o quanto pode confiar em cada achado.
5. **Limites declarados**: o que nao foi verificado fica registrado.
6. **Minimizacao**: dados pessoais desnecessarios sao removidos ou mascarados.
7. **Controlabilidade**: TLP, destinatarios e prazo de retencao estao definidos.

Se qualquer um desses principios falta, o relatorio precisa ser revisado antes da entrega.

### 16.1.4 Relatorio como parte do ciclo de inteligencia

O capitulo 2 apresentou o ciclo em sete etapas. O relatorio fecha o ciclo e realimenta o planejamento:

```text
Pergunta -> PIR -> Coleta -> Evidencia -> Analise -> Relatorio -> Decisao
                                                          |
                                                          +-> Novo PIR
```

Um bom relatorio gera perguntas melhores na proxima iteracao. Um mau relatorio gera duvidas sobre o propio trabalho.

---

## 16.2 Cadeia de custodia

Cadeia de custodia e o registro documentado do ciclo de vida da evidencia: quem coletou, quando, onde, com qual metodo, como foi armazenada, quem acessou e para onde foi transferida.

Ela nao existe apenas para processos judiciais. Em ambiente corporativo, a cadeia de custodia e o que permite responder a auditoria, a revisao por pares e a contestacao interna.

### 16.2.1 O que a cadeia de custodia precisa provar

| Pergunta | Campo que responde |
|---|---|
| O que e isso? | `evidence_id`, tipo de artefato, descricao |
| De onde veio? | `source_url`, `source_type`, `query` |
| Quando foi obtido? | `collected_at` em UTC |
| Quem obteve? | `collected_by` |
| Como foi obtido? | `method`, `tool`, `tool_version` |
| Nao foi alterado? | `sha256` e `verified_at` |
| Quem acessou depois? | `access_log` |
| Onde esta agora? | `storage_location`, `custodian` |
| Por quanto tempo fica? | `retention_until` |

Se alguma dessas perguntas nao tem resposta, a evidencia e fragil.

### 16.2.2 Registro minimo de evidencia

Use um registro estruturado. YAML funciona bem porque e legivel e versionavel.

```yaml
evidence_id: "EV-0007"
case_id: "CASE-2026-0142"
source_type: "public_web"
source_url: "https://example.org/public/page"
query: "site:example.org filetype:pdf"
collected_at: "2026-12-18T12:04:31Z"
collected_by: "analyst-a"
method: "manual browser search in isolated profile"
tool: "browser"
tool_version: "stable"
file_name: "EV-0007-page.html"
sha256: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
storage_location: "cases/CASE-2026-0142/evidence/EV-0007/"
custodian: "analyst-a"
confidence: "medium"
tlp: "AMBER"
retention_until: "2027-06-18"
notes: "Public page; no authentication used; no interaction with site."
```

O campo `notes` e importante. Ele registra o que **nao** foi feito, o que ajuda a demonstrar limites eticos depois.

### 16.2.3 Integridade com hash

O hash nao prova autenticidade da fonte, mas prova que o arquivo nao mudou desde o registro. Em OSINT, isso e suficiente para a maioria dos usos internos.

Comando seguro de geracao:

```bash
sha256sum EV-0007-page.html > EV-0007-page.html.sha256
cat EV-0007-page.html.sha256
```

Verificacao posterior:

```bash
sha256sum -c EV-0007-page.html.sha256
```

Saida esperada quando nada mudou:

```text
EV-0007-page.html: OK
```

Regras praticas:

- gere o hash **imediatamente** apos salvar o artefato;
- armazene o hash em arquivo separado, com o mesmo identificador;
- registre o timestamp da geracao no diario do caso;
- refaca o hash apos qualquer transformacao e registre a transformacao;
- nunca sobrescreva o artefato original.

### 16.2.4 Convencao de nomes

Nomes consistentes evitam confusao e facilitam scripts.

```text
<CASE_ID>-<EVIDENCE_ID>-<YYYYMMDD>-<short-description>.<ext>
```

Exemplos:

```text
CASE-2026-0142-EV-0007-20261218-public-page.html
CASE-2026-0142-EV-0008-20261218-dns-answer.txt
CASE-2026-0142-EV-0009-20261218-certificate.json
```

Regras:

- usar apenas letras minusculas, numeros, hifen e underline;
- nao usar espacos, acentos ou caracteres especiais;
- nunca reutilizar um `evidence_id`;
- manter o mesmo identificador no artefato, no registro e no relatorio.

### 16.2.5 Estrutura de diretorio do caso

```text
CASE-2026-0142/
├── 00-scope/
│   ├── scope.md
│   └── authorization.md
├── 01-plan/
│   ├── pirs.md
│   └── collection-plan.md
├── 02-evidence/
│   ├── EV-0007/
│   │   ├── EV-0007-page.html
│   │   ├── EV-0007-page.html.sha256
│   │   └── EV-0007.meta.yaml
│   └── EV-0008/
├── 03-analysis/
│   ├── notes.md
│   └── confidence-matrix.md
├── 04-report/
│   ├── executive.md
│   └── technical.md
├── 05-delivery/
│   ├── manifest.txt
│   └── receipt.txt
└── case-log.md
```

Essa estrutura e simples, mas responde auditorias comuns: escopo autorizado, plano, origem dos dados, analise, produto final e entrega.

### 16.2.6 Diario do caso

O diario (`case-log.md`) registra decisoes e eventos em ordem cronologica. Ele e diferente do registro de evidencias: um documenta artefatos, o outro documenta o processo.

```markdown
# Case Log — CASE-2026-0142

| Timestamp (UTC) | Actor | Event | Decision / Rationale |
|---|---|---|---|
| 2026-12-18T11:50:00Z | analyst-a | Case opened | Objective approved by manager |
| 2026-12-18T11:55:00Z | analyst-a | Scope reviewed | Personal data of unrelated persons excluded |
| 2026-12-18T12:04:31Z | analyst-a | EV-0007 collected | Public page; passive read only |
| 2026-12-18T12:06:10Z | analyst-a | Hash generated | SHA-256 stored separately |
| 2026-12-18T13:20:00Z | analyst-b | Peer review started | TLP:AMBER applied to draft |
| 2026-12-18T14:10:00Z | manager | Report approved | executive + technical versions released |
```

Bons registros de diario respondem ao "por que", nao apenas ao "o que".

### 16.2.7 Transferencia e entrega de evidencia

Toda transferencia deve ser registrada. Modelo:

```yaml
transfer_id: "TR-0002"
case_id: "CASE-2026-0142"
evidence_ids:
  - "EV-0007"
  - "EV-0008"
from: "analyst-a"
to: "incident-response-lead"
transferred_at: "2026-12-18T14:30:00Z"
channel: "approved internal repository"
integrity_check: "sha256 verified by recipient"
recipient_confirmed: true
tlp: "AMBER"
```

Checklist de transferencia:

```text
[ ] IDs das evidencias conferidos
[ ] Hashes recalculados pelo destinatario
[ ] Canal aprovado utilizado
[ ] TLP informado ao destinatario
[ ] Data e hora em UTC registradas
[ ] Confirmacao de recebimento arquivada
[ ] Diario do caso atualizado
```

### 16.2.8 Erros que quebram a cadeia

| Erro | Consequencia | Correcao |
|---|---|---|
| Coletar sem registrar origem | Achado inverificavel | Recoletar e documentar |
| Salvar em pasta pessoal | Perda de custodia | Mover para storage aprovado e registrar |
| Editar artefato original | Integridade duvidosa | Preservar original e criar copia derivada |
| Reutilizar ID | Confusao entre evidencias | ID unico por artefato |
| Compartilhar sem TLP | Divulgacao indevida | Definir TLP antes de enviar |
| Nao registrar accessos | Auditoria incompleta | Controlar acesso no repositorio |
| Apagar dado "irrelevante" | Perda de contexto | Manter com restricao ate revisao |

---

## 16.3 Classificacao de confianca

Confianca e a medida de quanto o leitor pode confiar em um achado. Ela nao e a mesma coisa que importancia, gravidade ou certeza absoluta.

### 16.3.1 Escala recomendada

| Nivel | Significado | Quando usar | Palavras adequadas |
|---|---|---|---|
| Alta | Corroborado por fontes independentes e metodo claro | Multiplas fontes concordam e nao ha contradicao | "confirmado", "verificado" |
| Media | Fonte unica confiavel ou duas fontes parciais | Ha evidencia solida, mas falta corroboracao | "indicado", "observado", "provavel" |
| Baixa | Fonte unica, dados antigos ou ambiguidade | Sinal inicial que precisa validacao | "possivel", "indicio", "nao confirmado" |
| Insuficiente | Nao ha base para afirmar | Dado isolado, homonimo, ruido | "inconclusivo", "nao verificado" |

Nunca use "certeza" em relatorio OSINT. Fontes abertas podem ser erradas, antigas, manipuladas ou incompletas.

### 16.3.2 Matriz de confianca por evidencia

Exemplo preenchido para caso hipotetico:

| ID | Achado | Fontes | Corroboracao | Idade do dado | Confianca |
|---|---|---|---|---|---|
| EV-0007 | Hostname publico em pagina institucional | 1 | Nenhuma | Recente | Media |
| EV-0008 | Registro DNS atual | 2 | Sim | Recente | Alta |
| EV-0009 | Certificado ativo | 2 | Sim | Recente | Alta |
| EV-0010 | Menção em forum antigo | 1 | Nenhuma | Antigo | Baixa |
| EV-0011 | Perfil com nome similar | 1 | Nao ha | Recente | Insuficiente |

Note que `EV-0011` nao entra no relatorio como fato. Entra apenas na secao de "nao verificado".

### 16.3.3 Corroboracao de verdadeiras fontes independentes

Duas fontes que copiaram a mesma informacao nao sao independentes.

```text
Fonte A: nota publicada no site oficial.
Fonte B: portal que republicou a nota oficial.
Resultado: uma fonte, nao duas.
```

Para ser independente, a segunda fonte deve ter origem distinta:

```text
Fonte A: resposta DNS publica.
Fonte B: registro de certificado publico.
Resultado: duas fontes independentes sustentam a existencia do nome.
```

### 16.3.4 Linguagem de incerteza

Troque afirmacoes absolutas por formulas responsaveis:

| Afirmacao fraca | Versao responsavel |
|---|---|
| "O servidor esta vulneravel" | "O host publico responde; sem teste autorizado nao ha conclusao sobre vulnerabilidade" |
| "E o funcionario da empresa" | "Ha perfil publico com nome similar; identidade nao confirmada" |
| "O dominio e malicious" | "O dominio apresenta caracteristicas observadas em campanhas; classificacao como suspeito, com confianca media" |
| "Vazou" | "Há referencia publica em fonte de terceiros; autenticidade dos dados nao verificada" |

### 16.3.5 Exemplo de reescrita

Antes:

```text
O subdominio dev.example.org esta exposto e vulneravel.
```

Depois:

```text
Achado: o nome dev.example.org aparece em registro DNS publico (EV-0008) e em
certificado publico (EV-0009), com confianca alta para existencia do nome.
Nao foi realizado qualquer teste de acesso. Nao ha conclusao sobre
vulnerabilidade, configuracao ou titularidade. Recomenda-se validacao pelo
time de inventario.
```

---

## 16.4 TLP e compartilhamento

TLP (Traffic Light Protocol) e um mecanismo simples para dizer quem pode receber uma informacao. Ele nao substitui classificacao sigilosa, mas evita os erros mais comuns de compartilhamento.

### 16.4.1 Os quatro niveis

| Cor | Significado | Como circular |
|---|---|---|
| TLP:WHITE | Divulgacao irrestrita permitida | Pode ser publicado, desde que legal e eticamente adequado |
| TLP:GREEN | Compartilhamento dentro da comunidade definida | Pode circular entre participantes do mesmo contexto |
| TLP:AMBER | Compartilhamento limitado a quem precisa saber | Restringir a destinatarios nomeados dentro da organizacao |
| TLP:RED | Informacao pessoal, nao compartilhar | Apenas entre as pessoas diretamente envolvidas |

Regra de ouro: na duvida, comece pelo nivel mais restritivo e reduza a restricao com aprovacao.

### 16.4.2 Aplicacao pratica

```yaml
report_id: "RPT-2026-0142"
title: "Public exposure review — example.org"
tlp: "AMBER"
allowed_recipients:
  - "security-lead"
  - "incident-response-lead"
prohibited_recipients:
  - "external partners"
  - "public channels"
created_at: "2026-12-18T14:00:00Z"
reviewed_at: "2026-12-18T14:10:00Z"
downgrade_requires: "manager approval"
```

### 16.4.3 Marcacao no documento

```
TLP:AMBER — Limited disclosure. Recipients only. Do not forward externally.

Relatorio Tecnico — CASE-2026-0142
```

A marcacao deve aparecer:

- no cabecalho;
- no rodape de cada pagina relevante;
- no nome do arquivo quando util;
- no assunto do email, se email for usado;
- no canal de chat, quando aplicavel.

### 16.4.4 Erros comuns de TLP

| Erro | Problema | Correcao |
|---|---|---|
| Marcar tudo como RED | Ninguem consegue trabalhar | Usar o menor nivel que proteja de fato |
| Marcar tudo como WHITE | Vazamento involuntario | Avaliar destinatario antes de definir |
| Compartilhar sem marcacao | Destinatario nao sabe a restricao | Sempre marcar |
| Rebaixar sem aprovacao | Perda de controle | Exigir aprovacao registada |
| Mudar TLP no meio do fluxo | Confusao entre versoes | Versionar o relatorio |

### 16.4.5 Matriz de destinatarios

| Destinatario | TLP minimo | Observacao |
|---|---|---|
| Analista autor do caso | RED | Acesso ao trabalho em andamento |
| Lider da equipe | AMBER | Precisa decidir encaminhamento |
| Juridico/privacidade | AMBER | Revisao de base legal e riscos |
| Time de ativos | AMBER | Remediacao tecnica |
| Comunicacao externa | GREEN ou WHITE | Somente apos aprovacao formal |
| Publico em geral | WHITE | Somente se nao houver dado pessoal ou risco |

---

## 16.5 Redacao do relatorio

A redacao e onde a analise se transforma em comunicacao. O objetivo e que um leitor ocupado entenda o essencial em poucos minutos e que um leitor tecnico consiga reproducir o caminho.

### 16.5.1 Executivo versus tecnico

| Aspecto | Relatorio executivo | Relatorio tecnico |
|---|---|---|
| Publico | Gestores, decisores | Analistas, engenheiros, auditores |
| Extensao | 1 a 3 paginas | 10 a 30 paginas |
| Foco | Decisao, risco, custo, prazo | Metodo, evidencia, detalhe, reproducao |
| Linguagem | Simples, sem jargao | Precisa, com termos tecnicos definidos |
| Conteudo | Resumo, impacto, recomendacao | Evidencias, comandos, hashes, limites |
| Pergunta central | "O que fazer?" | "Como voce sabe?" |

Os dois devem existir para casos relevantes. O executivo sem tecnico gera desconfianca; o tecnico sem executivo nao gera decisao.

### 16.5.2 Estrutura do relatorio executivo

```markdown
# Relatorio Executivo — <CASE_ID>

TLP: <cor>

## 1. Resumo em uma frase
<Qual decisao precisa ser tomada e qual e a recomendacao.>

## 2. Contexto
<Pedido original, autorizacao e prazo.>

## 3. Principais achados
| # | Achado | Impacto | Confianca |
|---|--------|---------|-----------|

## 4. Risco e impacto
<O que acontece se nada for feito. Linguagem de negocio.>

## 5. Recomendacoes
| Acao | Responsavel | Prioridade | Prazo |
|------|-------------|------------|-------|

## 6. Limites
<O que nao foi verificado e por que isso importa.>

## 7. Proximos passos
<Quem faz o que ate quando.>
```

### 16.5.3 Estrutura do relatorio tecnico

```markdown
# Relatorio Tecnico — <CASE_ID>

TLP: <cor>

## 1. Identificacao do caso
- case_id:
- requisitante:
- aprovador:
- periodo:
- versao:

## 2. Escopo e autorizacao
<Incluido, excluido, base autorizatoria, restricoes.>

## 3. PIRs e metodo
| PIR | Fonte | Metodo | Criterio de parada |
|-----|-------|--------|--------------------|

## 4. Inventario de evidencias
| ID | Origem | Metodo | Hash (short) | Confianca |
|----|--------|--------|--------------|-----------|

## 5. Achados detalhados
### 5.1 <Achado>
- Observacao:
- Evidencias:
- Interpretacao:
- Alternativas consideradas:
- Confianca:
- Limites:

## 6. Analise e correlacao
<Grafos, timelines, normalizacao, falsos positivos descartados.>

## 7. Recomendacoes tecnicas
<Acoes concretas, com responsaveis e verificacao.>

## 8. Privacidade e conformidade
<Bases legais, minimizacao, anonimizacao, retencao.>

## 9. Limites e vieses
<Fontes nao consultadas, ambiguidades, vieses possiveis.>

## 10. Apendices
- A: planilha de evidencias
- B: hashes completos
- C: diario do caso
```

### 16.5.4 Regras de linguagem

1. **Sujeito claro**: diga quem fez o que.
2. **Verbo no passado para acoes realizadas**: "foi consultada", "foi registrado".
3. **Presente para estado observado**: "o dominio resolve", "a pagina publica existe".
4. **Futuro apenas em recomendacao**: "deve ser validado", "recomenda-se".
5. **Sem adjetivos sem base**: evite "claramente", "obviamente", "sem duvida".
6. **Sem primeira pessoa opinativa**: prefira "a analise indica" a "eu acho".
7. **Um achado por paragrafo**: facilita revisao e citacao.

### 16.5.5 Tabelas de achados

Tabelas são o melhor formato para leitura rapida. Exemplo:

| ID | Achado | Evidencia | Confianca | Impacto | Acao sugerida |
|---|---|---|---|---|---|
| F-01 | Host publico fora do inventario | EV-0008, EV-0009 | Alta | Medio | Validar titularidade |
| F-02 | Documento publico com email interno | EV-0012 | Media | Baixo | Remover ou restringir |
| F-03 | Perfil com nome similar | EV-0011 | Insuficiente | Indeterminado | Nao agir; monitorar |

A coluna "Acao sugerida" impede que o leitor fique com um achado sem destino.

### 16.5.6 Recomendacoes acionaveis

Uma recomendacao boa tem quatro elementos:

```text
Acao: incluir dev.example.org no inventario de ativos.
Responsavel: time de inventario.
Prazo: 5 dias uteis.
Verificacao: entrada presente no inventario na proxima auditoria.
```

Recomendacoes fracas:

```text
"Melhorar a seguranca."
"Monitorar a situacao."
"Tomar cuidado com exposicao."
```

### 16.5.7 O que nao escrever

| Nao escrever | Motivo |
|---|---|
| Dados pessoais de pessoas sem relevancia | Viola minimizacao e pode causar dano |
| Endereco residencial ou rotina de pessoa | Risco de dano; fora do escopo defensivo |
| Passos que permitam replicar abuso | Mesmo com boa intencao, pode ser reutilizado |
| Credenciais, tokens ou segredos encontrados | Nunca reproduzir; apenas registrar local e notificar |
| Nomes de pessoas em contexto acusatorio | Risco juridico e reputacional |
| Conclusao sobre culpa ou intencao | OSINT observa, nao julga intencao |
| Detalhes de metodo sensivel sem necessidade | Pode revelar fonte ou abordagem protegida |

---

## 16.6 Modelo de relatorio executivo preenchido

Exemplo hipotetico autorizado. A empresa `example.org` contratou revisao de exposicao publica de seus dominios.

```markdown
TLP:AMBER — Limited disclosure. Recipients only.

# Relatorio Executivo — CASE-2026-0142

## 1. Resumo em uma frase
Tres nomes publicos associados a example.org nao estavam no inventario;
recomenda-se validacao de titularidade em ate 5 dias uteis.

## 2. Contexto
A diretoria de seguranca solicitou, em 18/12/2026, uma revisao de exposicao
publica de dominios corporativos. Escopo: nomes publicos vinculados a
example.org. Fora de escopo: sistemas privados, contas de pessoas e qualquer
forma de acesso nao autorizado.

## 3. Principais achados

| # | Achado | Impacto | Confianca |
|---|--------|---------|-----------|
| F-01 | dev.example.org com registro DNS e certificado ativos | Medio | Alta |
| F-02 | staging.example.org citado em documento publico | Medio | Media |
| F-03 | menção antiga a host retirado do ar | Baixo | Baixa |

## 4. Risco e impacto
Ativos fora do inventario podem ficar sem patch, monitoramento e responsavel.
Isso aumenta a chance de exposicao nao detectada. Nao ha evidencia, neste
trabalho, de acesso indevido ou de dado sensivel exposto.

## 5. Recomendacoes

| Acao | Responsavel | Prioridade | Prazo |
|------|-------------|------------|-------|
| Validar titularidade de dev.example.org | Time de inventario | P1 | 5 dias uteis |
| Revisar publicacao que cita staging.example.org | Time de comunicacao | P2 | 10 dias uteis |
| Registrar host antigo como historico | Time de inventario | P3 | 15 dias uteis |

## 6. Limites
Nao foram realizados testes de acesso, varreduras ativas nem tentativas de
autenticacao. A presenca de nome publico nao prova que o ativo pertence a
organizacao. Nao foram consultadas fontes que exigem credencial.

## 7. Proximos passos
O time de inventario confirma os tres nomes ate 23/12/2026. A lideranca de
seguranca recebe atualizacao na reuniao semanal.
```

### 16.6.1 Comentario sobre o exemplo

O relatorio executivo:

- responde ao pedido em uma frase;
- nao lista comandos;
- declara limites explicitamente;
- transforma achados em acoes com responsavel e prazo;
- nao contem dado pessoal desnecessario.

---

## 16.7 Modelo de relatorio tecnico preenchido

```markdown
TLP:AMBER — Limited disclosure. Recipients only.

# Relatorio Tecnico — CASE-2026-0142

## 1. Identificacao do caso
- case_id: CASE-2026-0142
- requisitante: Diretoria de Seguranca (ficticia)
- aprovador: Gestor de Seguranca (ficticio)
- periodo: 2026-12-18
- versao: 1.0

## 2. Escopo e autorizacao
Incluido: fontes publicas de DNS, certificados e documentos indexados para
example.org.
Excluido: sistemas privados, autenticacao, interacao com terceiros, dados de
pessoas nao relacionadas ao escopo.
Autorizacao: ordem de servico interna OSINT-2026-0142.

## 3. PIRs e metodo

| PIR | Fonte | Metodo | Criterio de parada |
|-----|-------|--------|--------------------|
| Quais nomes publicos aparecem? | Registros publicos | Consulta passiva | Duas consultas sem novos nomes |
| Quais documentos indexados citam o dominio? | Busca publica | `site:` e `filetype:` | 20 resultados revisados |

## 4. Inventario de evidencias

| ID | Origem | Metodo | Hash (short) | Confianca |
|----|--------|--------|--------------|-----------|
| EV-0008 | DNS publico | Consulta passiva | `9f2c...` | Alta |
| EV-0009 | Certificado publico | Consulta passiva | `a41d...` | Alta |
| EV-0012 | Documento indexado | Busca publica | `77be...` | Media |

## 5. Achados detalhados

### 5.1 F-01 — dev.example.org
- Observacao: nome aparece em consulta DNS publica e em certificado publico.
- Evidencias: EV-0008, EV-0009.
- Interpretacao: existe registro publico consistente para o nome.
- Alternativas consideradas: nome compartilhado por outro titular; registro
  historico mantido por terceiro.
- Confianca: alta para existencia do nome; nao avaliada titularidade.
- Limites: nenhum teste de acesso realizado.

### 5.2 F-02 — staging.example.org
- Observacao: nome citado em documento publico indexado.
- Evidencias: EV-0012.
- Interpretacao: citacao publica pode indicar uso interno do nome.
- Confianca: media.
- Limites: documento pode estar desatualizado.

## 6. Analise e correlacao
Os dois nomes com confianca alta aparecem em fontes independentes (DNS e
certificado). O nome `staging` tem fonte unica e foi mantido separado.

## 7. Recomendacoes tecnicas
1. Comparar os nomes com o inventario autorizado.
2. Atribuir responsavel por cada nome confirmado.
3. Remover citacao publica desnecessaria, se aprovado pelo time de comunicacao.
4. Registrar decisao no diario do caso.

## 8. Privacidade e conformidade
Foram coletados apenas dados tecnicos publicos. Nao houve coleta de dados
pessoais. TLP:AMBER. Retencao prevista: 180 dias, salvo prorrogação aprovada.

## 9. Limites e vieses
Fontes que exigem autenticacao nao foram consultadas. A ausencia de um nome
nas fontes consultadas nao prova sua inexistencia.

## 10. Apendices
- A: planilha completa de evidencias.
- B: hashes SHA-256 completos.
- C: diario do caso.
```

---

## 16.8 LGPD, GDPR e protecao de dados

OSINT lida com informacao. Quando essa informacao diz respeito a pessoa natural identificada ou identificavel, entram regras de protecao de dados.

Este capitulo oferece nocoes praticas, nao assessoria juridica. A lei aplicavel depende de pais, finalidade, setor e contrato.

### 16.8.1 Dados pessoais e dados sensiveis

| Categoria | Exemplo em OSINT | Cuidado |
|---|---|---|
| Dado pessoal | Nome publico associado a cargo | So manter se relevante ao PIR |
| Dado pessoal sensivel (LGPD) | Origem etnica, religiao, politica, saude, biometria, vida sexual | Evitar coleta; se imprescindivel, exigir base legal e aprovacao |
| Categoria especial (GDPR) | Dados de saude, crencas, orientacao sexual, biometria | Regras mais restritivas; exigir condicao especifica |
| Dado tecnico vinculado a pessoa | IP, email corporativo, username | Pode ser pessoal quando identificavel |
| Dado anonimizado | Contagem agregada sem possibilidade de reidentificacao | Fora do escopo da lei, se a anonimizacao for real |

Regra pratica: se existe duvida sobre identificabilidade, trate como pessoal.

### 16.8.2 Bases legais — visao simplificada

LGPD (Lei 13.709/2018, Brasil) prevê bases como:

- consentimento do titular;
- obrigacao legal ou regulatoria;
- tratamento pela administracao publica;
- legítimo interesse, observados limites e direitos do titular;
- execucao de contrato ou procedimentos preliminares;
- tutela da vida;
- protecao ao credito;
- processo judicial, administrativo ou arbitral;
-segurança publica e defesa, nas hipoteses legais;
- dados tornados publicos pelo proprio titular, nos limites da finalidade que determinou a divulgacao.

GDPR (UE) prevê seis bases no Artigo 6:

```text
consent
contract
legal obligation
vital interests
public task
legitimate interests
```

Para dados das categorias especiais, o GDPR exige uma condicao adicional (Artigo 9).

Aviso importante: "o dado e publico" **nao** e, por si so, uma base legal automatica para qualquer uso. Publicidade, finalidade e base legal sao perguntas diferentes.

### 16.8.3 Principios aplicaveis a OSINT

| Principio | Como aplicar na pratica |
|---|---|
| Legalidade, equidade e transparencia | Registrar objetivo, base e limite da coleta |
| Finalidade | Usar o dado apenas para o PIR definido |
| Minimizacao | Coletar o menor conjunto util |
| Exatidao | Verificar antes de tratar como fato |
| Limitacao de armazenamento | Aplicar prazo de retencao |
| Integridade e confidencialidade | Criptografar, controlar acesso, registrar hash |
| Responsabilizacao (accountability) | Documentar decisoes e estar pronto para auditoria |

### 16.8.4 Direitos do titular

Tanto LGPD quanto GDPR preveem direitos como:

- confirmacao e acesso aos dados;
- correcao de dados incompletos ou inexatos;
- anonimizacao, bloqueio ou eliminacao, quando cabivel;
- informacao sobre compartilhamentos;
- revogacao de consentimento, quando esse for a base;
- oposicao ao tratamento em certas hipoteses.

Em investigacao OSINT, isso significa:

1. saber que dados pessoais foram coletados;
2. conseguir localiza-los no caso;
3. conseguir remover ou mascarar quando nao forem mais necessarios;
4. registrar a decisao, inclusive a negativa fundamentada.

### 16.8.5 Registro de operacoes de tratamento

Organizacoes maduras mantem um inventario de tratamentos. Na pratica:

```yaml
activity_id: "OSINT-REVIEW-001"
purpose: "Authorized review of public technical exposure"
data_categories:
  - "public technical identifiers"
  - "corporate email addresses in public documents"
data_subjects:
  - "employees whose names appear in public documents"
legal_basis: "legitimate interest / contractual diligence (confirm with legal)"
retention: "180 days"
recipients:
  - "security leadership"
  - "legal/privacy for review"
security_measures:
  - "access control"
  - "encryption at rest"
  - "hash verification"
  - "case log"
cross_border_transfer: "none in this case"
```

Esse registro ajuda a responder auditorias e a justificar cada escolha.

### 16.8.6 Avaliacao de impacto

Quando o tratamento pode gerar risco alto a titulares, avalie previamente:

```text
[ ] Qual e o risco para a pessoa?
[ ] O dado e sensivel?
[ ] Ha correlacao que aumenta o risco?
[ ] Ha possibilidade de erro ou homonimia?
[ ] Quem pode ser prejudicado?
[ ] A mitigacao reduce o risco?
[ ] A documentacao esta pronta?
```

Se o risco for alto e nao houver mitigacao, o caminho e nao coletar.

### 16.8.7 Transferencia internacional e terceiros

Pontos de atencao:

- ferramentas em nuvem podem processar dados em outro pais;
- provedores de busca e arquivo podem manter copies;
- compartilhar com filial ou fornecedor pode exigir contrato e base adequada;
- o TLP controla a circulacao, mas nao substitui regras de transferencia.

Antes de usar uma ferramenta, pergunte: onde o dado fica, por quanto tempo e quem mais acessa?

### 16.8.8 Incidentes e comunicacao

Se houver incidente envolvendo dados coletados:

- preservar evidencias e diario do caso;
- classificar o alcance e o risco;
- acionar o time de privacidade/seguranca;
- seguir o fluxo definido pela politica interna;
- comunicar autoridades e titulares conforme a lei aplicavel.

O GDPR prevê comunicacao à autoridade de supervisao em prazo definido (72 horas, quando aplicavel) e comunicacao ao titular quando ha risco alto. A LGPD exige comunicacao em prazo razoavel, com detalhamentos definidos em norma da autoridade nacional. Confira sempre a regra vigente e a orientacao do seu time juridico.

---

## 16.9 Retencao e descarte

Reter dados para sempre e uma forma de criar risco. Toda investigacao precisa de prazo de guarda.

### 16.9.1 Politica de retencao

Uma politica simples define:

- o que e retido;
- por quanto tempo;
- onde;
- quem aprova prorrogação;
- como e o descarte;
- como a excecao e registrada.

```yaml
case_id: "CASE-2026-0142"
default_retention_days: 180
retention_starts_at: "2026-12-18"
retention_until: "2027-06-16"
extension_allowed: true
extension_requires: "privacy + legal approval"
disposal_method: "secure deletion approved by policy"
disposal_record: "cases/CASE-2026-0142/05-delivery/disposal.txt"
exceptions:
  - "legal hold"
  - "ongoing incident response"
```

### 16.9.2 Tabela de prazos hipotetica

Esta tabela e um exemplo de referencia interna, nao uma regra legal universal:

| Tipo de dado | Prazo sugerido | Justificativa |
|---|---|---|
| Metadados de evidencia | 180 dias | Auditoria de curto/medio prazo |
| Artefatos publicos sem dado pessoal | 90 dias | Volume e necessidade limitada |
| Relatorio executivo | 365 dias | Historico de decisoes |
| Relatorio tecnico | 365 dias | Reproducao e revisao |
| Dados pessoais relevantes | 30 a 90 dias | Minimizacao |
| Dados sensiveis | Evitar coleta; se inevitavel, prazo minimo e aprovado | Risco elevado |
| Registro de entrega | 365 dias | Comprovacao de aceite |

### 16.9.3 Descarte seguro

Checklist de descarte:

```text
[ ] Prazo expirado ou aprovacao de descarte obtida
[ ] Lista de arquivos revisada
[ ] Excecoes verificadas (legal hold, incidente ativo)
[ ] Copias em storage secundario identificadas
[ ] Descarte executado conforme politica
[ ] Registro de descarte criado
[ ] Diario do caso atualizado
[ ] Confirmacao do responsavel arquivada
```

Registro de descarte:

```yaml
disposal_id: "DP-0003"
case_id: "CASE-2026-0142"
disposed_at: "2027-06-16T09:00:00Z"
disposed_by: "privacy-officer"
scope: "evidence artifacts and derived copies"
method: "policy-approved secure deletion"
exception_checked: true
receipt: "cases/CASE-2026-0142/05-delivery/disposal.txt"
```

### 16.9.4 Excecoes e legal hold

Excecoes comuns:

- processo judicial ou administrativo em andamento;
- investigacao interna ainda aberta;
- requisicao de autoridade;
- necessidade de comparacao com caso futuro, aprovada formalmente.

Regra: se uma excecao existe, ela deve ser **escrita**, com responsavel e data de revisao. Excecao verbal nao existe para auditoria.

---

## 16.10 Anonimizacao, pseudonimizacao e minimizacao

### 16.10.1 Diferencas

| Termo | O que e | Reidentificacao | Exemplo |
|---|---|---|---|
| Minimizacao | Coletar apenas o necessario | Nao se aplica diretamente | Registrar dominio, nao historia pessoal |
| Pseudonimizacao | Substituir identificador por pseudonimo, com chave guardada a parte | Possivel com a chave | `user-042` no lugar do nome |
| Anonimizacao | Remover identificacao de forma irreversivel | Nao deve ser possivel | Contagem agregada de ocorrencias |
| Mascaramento | Ocultar parte do dado | Pode ser reversivel em alguns casos | `a***@example.org` |

### 16.10.2 Tecnicas de mascaramento

Exemplo de antes e depois:

```text
Antes:
Joao da Silva, joao.silva@example.org, publicado em 2025-03-02.

Depois (relatorio):
Nome mascarado: J*** S***
Email: [redacted]
Data: 2025-03-02
Motivo da retencao: data e relevante para cronologia; identidade nao e necessaria.
```

Outras tecnicas:

- remover nomes de pessoas sem relevancia;
- substituir usuarios por codigos internos do caso;
- arredondar datas quando a precisao nao importa;
- agregar contagens em vez de listar individuos;
- eliminar campos de localizacao fina.

### 16.10.3 Riscos de reidentificacao

Anonimizacao fraca e um erro comum. Exemplo:

```text
"Analista de seguranca de 34 anos na empresa X que participou do evento Y."
```

Mesmo sem nome, a combinacao pode identificar a pessoa.

Regras:

- quantos mais atributos, maior o risco;
- dados raros sao mais identificaveis;
- correlacao com outras fontes pode reidentificar;
- teste simples: uma pessoa comum conseguiria adivinhar? Se sim, nao esta anonimizado.

### 16.10.4 Quando nao anonimizar

Em relativos de cadeia de custodia, anonimizar pode destruir contexto. Nesses casos:

- mantenha o dado original no cofre de evidencias;
- use versao mascarada no relatorio;
- registre a relacao entre original e mascarado em local restrito;
- documente o motivo da excecao.

```text
Evidencia (restrito): EV-0012 contem nome completo.
Relatorio (AMBER): "representante da organizacao (nome mascarado)".
Registro de correlacao: RED, acesso apenas a lideranca e privacidade.
```

### 16.10.5 Fluxo de decisao

```text
O dado e pessoal?
  nao -> pode seguir, com minimizacao
  sim -> e necessario para o PIR?
          nao -> remover
          sim -> pode ser mascarado sem perder valor?
                  sim -> mascarar no relatorio
                  nao -> manter restrito, registrar base legal e prazo
```

---

## 16.11 Entrega e distribuicao

### 16.11.1 Canais adequados

| Canal | Uso adequado | Cuidado |
|---|---|---|
| Repositorio interno aprovado | Padrao para relatorios | Controlar permissoes |
| Email corporativo | Encaminhamento curto | Evitar anexos grandes e reenvio |
| Portal de casos | Casos recorrentes | Registrar acesso |
| Chat corporativo | Aviso de disponibilidade | Nao colar conteudo sensivel |
| Midia removivel | Raramente necessaria | Criptografar e registrar |

Evite canais pessoais, links publicos e servicos nao aprovados.

### 16.11.2 Controle de acesso

Antes de entregar:

```text
[ ] Destinatarios nomeados
[ ] Permissoes minimas aplicadas
[ ] TLP marcado
[ ] Link nao publico
[ ] Anexos sem dados desnecessarios
[ ] Versao correta selecionada
```

### 16.11.3 Verificacao de integridade na entrega

O destinatario deve receber tambem o manifesto:

```text
CASE-2026-0142 — Delivery Manifest
generated_at: 2026-12-18T14:25:00Z
tlp: AMBER
files:
  - name: executive.md
    sha256: 3f9a...
  - name: technical.md
    sha256: b72c...
  - name: evidence-index.csv
    sha256: 1c44...
```

O destinatario confere os hashes e registra o resultado. Isso evita a duvida "sera que recebi a versao certa?".

### 16.11.4 Confirmacao de recebimento

```yaml
receipt_id: "RC-0002"
case_id: "CASE-2026-0142"
recipient: "incident-response-lead"
received_at: "2026-12-18T15:02:00Z"
integrity_verified: true
version: "1.0"
tlp_acknowledged: "AMBER"
actions_acknowledged: true
```

Sem confirmacao, o relatorio foi enviado, mas nao foi entregue.

---

## 16.12 Revisao e garantia de qualidade

### 16.12.1 Revisao por pares

Toda analise relevante deve passar por segunda pessoa. O revisor nao precisa refazer o trabalho; ele precisa questionar:

- a pergunta foi respondida?
- a evidencia sustenta a afirmacao?
- a confianca esta coerente?
- ha dado pessoal desnecessario?
- o TLPesta correto?
- as recomendacoes sao executaveis?

### 16.12.2 Checklist de revisao tecnica

```text
[ ] PIRs do relatorio batem com o plano aprovado
[ ] Cada achado tem pelo menos uma evidencia
[ ] IDs de evidencia existem no indice
[ ] Hashes foram verificados
[ ] Metodo descrito de forma reproduzivel
[ ] Confianca atribuida e justificada
[ ] Falsos positivos descartados estao registrados
[ ] Limites e fontes nao consultadas estao listados
[ ] Recomendacoes tem responsavel e prazo
[ ] Versao e data estao corretas
```

### 16.12.3 Checklist de revisao juridica e de privacidade

```text
[ ] Finalidade documentada
[ ] Base legal indicada e confirmada
[ ] Dados pessoais minimizados
[ ] Dados sensiveis ausentes ou justificados
[ ] Mascaramento aplicado onde necessario
[ ] Retencao definida
[ ] Destinatarios autorizados
[ ] TLP definido
[ ] Sem acusacao sobre intencao de pessoa
[ ] Sem detalhes que permitam dano a terceiros
```

### 16.12.4 Correcoes e versoes

Erros acontecem. O que nao pode acontecer e esconder a correcao.

```text
v1.0 — 2026-12-18 — versao inicial aprovada.
v1.1 — 2026-12-19 — correcao do campo de confianca do achado F-02.
v1.2 — 2026-12-20 — remocao de email pessoal incluido por engano.
```

Regras:

- nunca apagar a versao anterior sem registrar;
- explicar a mudanca em poucas linhas;
- avisar destinatarios quando a correcao afetar decisao;
- atualizar o manifesto e os hashes.

---

## 16.13 Metricas de qualidade do relatorio

Metricas ajudam a melhorar o processo. Metricas mal escolhidas incentivam o comportamento errado.

### 16.13.1 Metricas uteis

| Metrica | Como medir | O que indica |
|---|---|---|
| Cobertura de PIRs | PIRs respondidos / PIRs planejados | Completude |
| Rastreabilidade | Achados com evidencia / total de achados | Solidez |
| Taxa de correcao | Relatorios com correcao / total | Qualidade de revisao |
| Tempo de entrega | Dias entre aprovacao e entrega | Previsibilidade |
| Aceite do requisitante | Relatorios aceitos / entregues | Adequacao ao pedido |
| Remediacoes concluidas | Acoes fechadas / recomendacoes | Impacto real |
| Incidentes de privacidade | Contagem no periodo | Controle de dados |

### 16.13.2 Metricas enganosas

| Metrica | Por que engana |
|---|---|
| Numero de paginas | Relatorio longo pode ser ruidoso |
| Numero de evidencias | Volume nao significa qualidade |
| Numero de ferramentas usadas | Ferramenta nao e resultado |
| Velocidade isolada | Rapidez pode esconder revisao ausente |
| Contagem de "achados" | Incentiva inflar itens irrelevantes |

### 16.13.3 Exemplo de painel simples

```yaml
period: "2026-Q4"
reports_delivered: 12
pir_coverage_average: "94%"
findings_with_evidence: "98%"
reports_with_correction: "2/12"
average_delivery_days: 3
remediations_closed: "31/38"
privacy_incidents: 0
```

Meta: usar numeros para aprender, nao para punir analista por caso dificil.

### 16.13.4 Revisao de metricas com o requisitante

Pergunte periodicamente:

```text
[ ] O relatorio respondeu o que voce precisava?
[ ] Alguma recomendacao ficou ambigua?
[ ] Houve informacao demais? De menos?
[ ] O nivel de confianca ajudou na decisao?
[ ] A entrega chegou em tempo util?
```

---

## 16.14 Casos hipoteticos autorizados

Os casos abaixo sao ficticios e servem para praticar o formato.

### 16.14.1 Caso A — exposicao de dominio

```text
Situacao: empresa ficticia solicita revisao de nomes publicos.
Autorizacao: ordem interna assinada pelo gestor.
PIR: quais nomes publicos aparecem em DNS e certificados?
Evidencias: EV-0008, EV-0009, EV-0012.
Confianca: alta para nomes com duas fontes; media para citacao unica.
Entrega: executivo (1 pagina) + tecnico (8 paginas), TLP:AMBER.
Resultado: tres nomes enviados ao inventario; nenhum acesso realizado.
```

Licao: o valor nao foi o volume de nomes, mas a lista validada com responsavel.

### 16.14.2 Caso B — verificacao jornalistica

```text
Situacao: veiculo solicita verificacao de imagem atribuida a evento publico.
Autorizacao: editor responsavel definiu escopo e prazo.
PIR-1: a imagem aparece em publicacoes anteriores?
PIR-2: ha elementos visuais compativeis com o local alegado?
PIR-3: ha fonte independente com o mesmo contexto?
Evidencias: capturas publicas com hash, notas de proveniencia.
Confianca: media; imagem nao corroborada por fonte independente.
Entrega: texto com classificacao "inconclusivo" e explicacao dos limites.
Resultado: publicacao evitou afirmar fato nao verificado.
```

Licao: "inconclusivo" e uma saida valida e, muitas vezes, a mais responsavel.

### 16.14.3 Caso C — due diligence contratual

```text
Situacao: contratante solicita avaliacao de exposicao publica de fornecedor.
Autorizacao: contrato previa avaliacao de risco de informacao publica.
Escopo: dominios, documentos publicos e menções em comunicados oficiais.
Fora de escopo: funcionarios como pessoas fisicas, mensagens privadas.
Evidencias: indice com 14 itens, todos publicos e nao sensiveis.
Entrega: relatorio executivo com tres recomendacoes contratuais.
Resultado: clausula de notificacao de exposicao incluida no contrato.
```

Licao: manter o escopo contratual evita que due diligence vire investigacao pessoal.

---

## 16.15 Limites eticos e legais

### 16.15.1 O que este capitulo nao autoriza

Este capitulo nao autoriza:

- doxxing, stalking ou vigilancia de pessoa;
- phishing, engenharia social enganosa ou roubo de credencial;
- brute force, credential stuffing ou tentativas de acesso nao autorizado;
- burla de controles de acesso ou exploracao de vulnerabilidade;
- publicacao de dado pessoal com finalidade de exposicao ou humilhacao;
- destruicao ou alteracao de evidencia para favorecer uma narrativa;
- uso de informacao obtida ilicitamente, mesmo que "pareca util".

### 16.15.2 Regras de ouro

```text
1. Sem objetivo legitimo, nao ha relatorio.
2. Sem evidencia rastreavel, nao ha afirmacao.
3. Sem confianca declarada, nao ha interpretacao confiavel.
4. Sem TLP, nao ha compartilhamento seguro.
5. Sem base legal e prazo, nao ha retencao de dado pessoal.
6. Sem revisao, nao ha entrega de caso relevante.
7. Sem limites escritos, nao ha trabalho defensivel.
```

### 16.15.3 Quando parar

Pare e escale imediatamente se:

- aparecer dado sensivel fora do escopo;
- aparecer evidencia de vitima identificavel;
- alguem pedir acao que fira a lei ou a politica;
- a conclusao depende de dados obtidos de forma duvidosa;
- o relatorio puder ser usado para dano a pessoa.

Parar e decisao tecnica correta, nao fracasso.

---

## 16.16 Checklist mestre de fechamento

```text
[ ] Objetivo e autorizacao conferidos
[ ] Escopo respeitado
[ ] Evidencias com ID unico
[ ] Origem, metodo e timestamp registrados
[ ] Hashes gerados e verificados
[ ] Diario do caso atualizado
[ ] Confianca atribuida por achado
[ ] Limites e nao verificados listados
[ ] Dados pessoais minimizados ou mascarados
[ ] Base legal e retencao registradas
[ ] TLP definido e marcado
[ ] Relatorio executivo escrito
[ ] Relatorio tecnico escrito
[ ] Recomendacoes com responsavel e prazo
[ ] Revisao tecnica concluida
[ ] Revisao de privacidade concluida
[ ] Manifestos e hashes conferidos
[ ] Entrega com destinatarios nomeados
[ ] Confirmacao de recebimento arquivada
[ ] Prazo de descarte agendado
```

---

## Exercicios

1. Crie um registro `EV-0013` completo para uma pagina publica hipotetica, incluindo hash, TLP e retencao.
2. Monte a estrutura de diretorio de um caso com tres evidencias e um diario com cinco eventos.
3. Reescreva cinco afirmacoes excessivas usando linguagem de confianca adequada.
4. Classifique um relatorio hipotetico em TLP e justifique o nivel escolhido.
5. Escreva um relatorio executivo de uma pagina para o caso A deste capitulo.
6. Escreva um relatorio tecnico com secao de limites para o caso B.
7. Transforme tres recomendacoes vagas em acoes com responsavel, prazo e verificacao.
8. Aplique mascaramento a um exemplo com nome, email e data, e explique o que ficou retido.
9. Monte uma tabela de retencao para cinco categorias de dado e justifique cada prazo.
10. Revise um relatorio hipotetico com os dois checklists de revisao e liste as correcoes.
11. Escolha cinco metricas para um trimestre e explique por que nao usaria "numero de paginas".
12. Descreva o que fazer ao encontrar dado pessoal sensivel no meio da analise.

---

## Referencias

- FIRST, Traffic Light Protocol (TLP) — definicoes e regras de uso.
- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- NIST SP 800-53, controls de seguranca e privacidade (familias AC, AU, SI).
- ENISA, Threat Intelligence process and information sharing guidance.
- Lei 13.709/2018 (LGPD) — principios, bases legais e direitos do titular.
- Regulamento Geral sobre a Protecao de Dados (GDPR/UE) — Artigos 5, 6, 9, 15, 17, 33 e 34.
- Orientacoes da autoridade nacional de protecao de dados sobre incidentes e communicacao.
- MITRE ATT&CK, tatica Reconnaissance — contexto defensivo.
- Documentacao de `sha256sum` e boas praticas de integridade de arquivos.
