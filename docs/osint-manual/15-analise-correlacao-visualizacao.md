---
layout: default
title: "15-analise-correlacao-visualizacao"
---

# Capitulo 15 — Analise, Correlacao e Visualizacao

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Transformar dados OSINT normalizados em analise util para decisao defensiva.
- Aplicar tecnicas de deduplicacao, entidade-resolucao e normalizacao para correlacao.
- Construir timelines confiaveis a partir de eventos com timestamps e procedencia.
- Modelar relacoes entre ativos, contas, dominios e indicadores com grafos.
- Usar scoring de confianca para separar fato, inferencia e hipotese.
- Identificar falsos positivos, ambiguidades e explicacoes alternativas.
- Criar visualizacoes com Mermaid, JSON e CSV sem distorcer a evidencia.
- Conduzir revisao por pares para reduzir vies e erro analitico.
- Documentar rastreabilidade entre conclusao, evidencia e fonte.
- Comunicar achados com clareza, limites e recomendacoes acionaveis.

---

## 15.1 Do dado bruto a inteligencia

Coleta nao e o fim da investigacao. Em OSINT, o valor aparece quando dados dispersos viram entendimento confiavel.

Uma lista de dominios, posts, certificados e alertas nao responde sozinha. O analista precisa perguntar:

- quais itens se referem ao mesmo ativo?
- quais eventos estao conectados?
- o que e comprovado e o que e inferido?
- existe explicacao alternativa?
- qual decisao esse achado suporta?

### 15.1.1 Pipeline analitico

```text
Dados normalizados
   -> deduplicacao
   -> resolucao de entidades
   -> correlacao
   -> timeline
   -> avaliacao de confianca
   -> visualizacao
   -> revisao por pares
   -> relatorio
```

### 15.1.2 Tipos de produto analitico

| Produto | Pergunta que responde | Exemplo |
|---|---|---|
| Inventario | O que existe? | lista de dominios autorizados |
| Correlacao | O que se relaciona? | dominio, IP, certificado e ticket |
| Timeline | O que aconteceu e quando? | sequencia de criacao e uso |
| Avaliacao | Qual o risco? | phishing ativo com alta confianca |
| Hipotese | O que pode explicar? | typo domain vs campanha coordenada |
| Recomendacao | O que fazer? | takedown, bloqueio, reset |

### 15.1.3 Erro comum

```text
Erro: "Temos muitos dados, portanto temos certeza."
Correcao: volume nao substitui qualidade, procedencia e corroboracao.
```

### 15.1.4 Resultado esperado da analise

Um bom resultado analitico:

- responde a pergunta original;
- distingue evidencia de opiniao;
- mostra incertezas;
- aponta lacunas;
- permite reproducao por outro analista;
- recomenda acao proporcional.

---

## 15.2 Modelagem de dados para correlacao

Correlacao depende de modelo consistente. Antes de ligar pontos, defina o que e um ponto.

### 15.2.1 Entidades comuns

| Entidade | Identificador sugerido | Observacao |
|---|---|---|
| Domain | nome canonico | normalizar minusculas/ponto |
| IP | endereco IP | pode mudar; usar com timestamp |
| URL | URL canonica | cuidado com parametros |
| Certificate | fingerprint/hash | util para pivot seguro |
| Organization | ID interno | evitar confundir nomes parecidos |
| Account | plataforma + handle | handle pode ser reutilizado |
| Email | endereco mascarado/hash | tratar como dado pessoal |
| Incident | case_id/ticket | conecta evidencias |
| Artifact | hash + storage ref | manter cadeia de custodia |

### 15.2.2 Campos minimos

```yaml
record_minimum:
  - record_id
  - case_id
  - entity_type
  - entity_value
  - source
  - observed_at
  - collected_by
  - confidence
```

### 15.2.3 Exemplo em JSON

```json
{
  "record_id": "rec-001",
  "case_id": "OSINT-CASE-015",
  "entity_type": "domain",
  "entity_value": "login-example.example",
  "source": "public_dns",
  "observed_at": "2026-12-18T09:00:00Z",
  "collected_by": "analyst-a",
  "confidence": "high",
  "attributes": {
    "ip": "203.0.113.10",
    "asn": "64500"
  }
}
```

### 15.2.4 Exemplo em CSV

```csv
record_id,case_id,entity_type,entity_value,source,observed_at,collected_by,confidence
rec-001,OSINT-CASE-015,domain,login-example.example,public_dns,2026-12-18T09:00:00Z,analyst-a,high
rec-002,OSINT-CASE-015,ip,203.0.113.10,public_dns,2026-12-18T09:00:00Z,analyst-a,high
rec-003,OSINT-CASE-015,domain,login-example.example,public_tls,2026-12-18T09:05:00Z,analyst-a,high
rec-004,OSINT-CASE-015,ticket,SUP-4421,internal_support,2026-12-18T09:20:00Z,analyst-b,high
```

### 15.2.5 Quando usar JSON vs CSV

| Formato | Bom para | Limite |
|---|---|---|
| CSV | tabelas, filtros, planilhas, importacao simples | campos aninhados ficam ruins |
| JSON | estrutura aninhada, atributos variaveis, pipelines | menos amigavel para revisao rapida |
| JSONL | processamento em lote e logs | nao e ideal para planilha manual |
| Markdown | relatorio final | nao e formato de dados primario |

### 15.2.6 Regra de compatibilidade

Mantenha um identificador estavel entre formatos:

```text
record_id deve ser o mesmo no CSV, JSON, timeline e relatorio.
```

Sem isso, a rastreabilidade quebra.

---

## 15.3 Normalizacao e deduplicacao

Dados de fontes diferentes quase nunca chegam iguais. A mesma entidade pode aparecer com grafias diferentes.

### 15.3.1 Tipos de duplicata

| Tipo | Exemplo | Risco |
|---|---|---|
| Duplicata exata | mesmo registro repetido | inflar contagem |
| Duplicata canonica | `Example.com` e `example.com` | criar entidade falsa |
| Duplicata semantica | mesma URL com tracking | quebrar correlacao |
| Duplicata temporal | mesmo ativo observado em horas diferentes | confundir com mudanca |
| Falso merge | duas pessoas com mesmo nome | atribuicao incorreta |

### 15.3.2 Regras de normalizacao

```text
- dominios: lowercase, remover ponto final, trim
- URLs: normalizar esquema/host, remover fragmento quando irrelevante
- timestamps: UTC ISO-8601
- nomes: preservar original, criar campo normalizado separado
- telefones/emails: tratar como PII, mascarar e usar hash quando necessario
```

### 15.3.3 Exemplo de dedupe em Python

```python
#!/usr/bin/env python3
"""Deduplicate normalized OSINT records by a business key."""

from __future__ import annotations

import csv
import json
from pathlib import Path


def business_key(row: dict[str, str]) -> str:
    return "|".join(
        [
            row["case_id"].strip(),
            row["entity_type"].strip().lower(),
            row["entity_value"].strip().lower(),
            row["source"].strip().lower(),
            row["observed_at"].strip(),
        ]
    )


def main() -> int:
    input_path = Path("data/normalized/records.csv")
    output_path = Path("data/normalized/records_deduped.csv")
    report_path = Path("data/reports/dedupe_report.json")
    output_path.parent.mkdir(parents=True, exist_ok=True)
    report_path.parent.mkdir(parents=True, exist_ok=True)

    seen: set[str] = set()
    kept: list[dict[str, str]] = []
    duplicates = 0

    with input_path.open("r", encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        fieldnames = reader.fieldnames or []
        for row in reader:
            key = business_key(row)
            if key in seen:
                duplicates += 1
                continue
            seen.add(key)
            kept.append(row)

    with output_path.open("w", encoding="utf-8", newline="") as handle:
        writer = csv.DictWriter(handle, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(kept)

    report = {"kept": len(kept), "duplicates": duplicates}
    report_path.write_text(json.dumps(report, indent=2, ensure_ascii=False) + "\n", encoding="utf-8")
    print(json.dumps(report, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 15.3.4 Dedupe nao e apagar historico

Um registro repetido pode ser descartado da tabela analitica, mas o evento original ainda pode importar.

```text
Tabela analitica: 1 linha para o indicador.
Historico: 5 observacoes ao longo do tempo.
```

Mantenha as duas visoes quando necessario.

### 15.3.5 Sinais de falso merge

- mesmo nome, contextos geograficos diferentes;
- mesmo handle em plataformas diferentes sem prova de vinculo;
- mesmo dominio com proprietarios distintos ao longo do tempo;
- mesmo IP compartilhado por hosting;
- mesma foto usada por contas nao relacionadas.

Quando houver ambiguidade, nao una. Crie duas entidades e registre a incerteza.

---

## 15.4 Correlacao de entidades e relacionamentos

Correlacao e a ligacao entre entidades baseada em evidencia. O vinculo precisa ter tipo e justificativa.

### 15.4.1 Tipos de relacionamento

| Relacao | Exemplo | Evidencia tipica |
|---|---|---|
| resolves_to | dominio -> IP | DNS |
| uses_certificate | dominio -> cert | TLS handshake publico |
| mentioned_in | dominio -> ticket | suporte interno |
| similar_to | dominio -> dominio | padrao de nome |
| registered_by | dominio -> registrant | RDAP/WHOIS publico |
| observed_at | entidade -> tempo | log/timestamp |
| related_to_case | indicador -> caso | ID de caso |

### 15.4.2 Modelo de aresta

```json
{
  "edge_id": "edge-001",
  "case_id": "OSINT-CASE-015",
  "from": "domain:login-example.example",
  "to": "ip:203.0.113.10",
  "relation": "resolves_to",
  "source": "public_dns",
  "observed_at": "2026-12-18T09:00:00Z",
  "confidence": "high",
  "evidence_ids": ["rec-001", "rec-002"]
}
```

### 15.4.3 Correlacao forte vs fraca

| Forca | Criterio | Exemplo |
|---|---|---|
| Forte | identificador tecnico unico compartilhado | mesmo fingerprint de certificado |
| Media | multiplos sinais consistentes | dominio similar + mesmo IP + campanha |
| Fraca | similaridade superficial | nomes parecidos |
| Invalida | sem evidencia | "parece o mesmo grupo" |

### 15.4.4 Regra de correlacao

```text
Toda aresta deve apontar para pelo menos uma evidencia.
Se nao aponta, e hipotese visual, nao correlacao.
```

### 15.4.5 Exemplo de correlacao segura

```text
Evidencia A: dominio suspeito resolve para IP X.
Evidencia B: pagina publica no dominio usa logo da marca.
Evidencia C: clientes abriram tickets no mesmo horario.

Correlacao permitida: dominio suspeito esta relacionado a campanha de phishing.
Correlacao nao permitida: o mesmo ator fez o incidente do ano passado.
```

### 15.4.6 Matriz de corroboracao

| Achado | Fonte 1 | Fonte 2 | Fonte 3 | Confianca |
|---|---|---|---|---|
| Dominio ativo | DNS | HTTP publico | ticket interno | Alta |
| Marca imitada | screenshot | texto da pagina | denuncia cliente | Alta |
| Relacao com outro caso | padrao de nome | nenhum | nenhum | Baixa |
| Exposicao de credencial | alerta licenciado | logs IAM | sem confirmacao externa | Media/Alta |

---

## 15.5 Timelines

Timeline e uma das ferramentas mais uteis para reduzir confusao. Ela organiza eventos no tempo e mostra lacunas.

### 15.5.1 Regras de timeline

- usar UTC sempre que possivel;
- guardar timezone original quando relevante;
- distinguir hora observada de hora do evento;
- nao inventar ordem quando timestamps faltam;
- marcar incerteza.

### 15.5.2 Campos de evento

```csv
event_id,case_id,event_time,event_type,entity,source,confidence,evidence_id,notes
evt-001,OSINT-CASE-015,2026-12-18T08:40:00Z,certificate_issued,login-example.example,public_tls,high,rec-003,certificate observed
evt-002,OSINT-CASE-015,2026-12-18T09:00:00Z,dns_observed,login-example.example,public_dns,high,rec-001,A record observed
evt-003,OSINT-CASE-015,2026-12-18T09:20:00Z,support_ticket,SUP-4421,internal_support,high,rec-004,customer complaint
evt-004,OSINT-CASE-015,2026-12-18T09:45:00Z,takedown_requested,login-example.example,abuse_workflow,high,rec-010,request submitted
```

### 15.5.3 Timeline em Mermaid

```mermaid
timeline
    title Caso OSINT-CASE-015 - Timeline defensiva
    2026-12-18T08:40:00Z : Certificado observado
    2026-12-18T09:00:00Z : DNS resolve para IP publico
    2026-12-18T09:20:00Z : Ticket de cliente recebido
    2026-12-18T09:45:00Z : Takedown solicitado
    2026-12-18T10:15:00Z : Dominio bloqueado internamente
```

### 15.5.4 Timeline com lacunas

Quando falta dado, mostre a lacuna:

```text
08:40Z certificado observado
09:00Z DNS observado
09:01Z-09:19Z sem dados de suporte (lacuna)
09:20Z ticket recebido
```

Lacuna nao e prova de inatividade.

### 15.5.5 Evento observado vs evento real

| Campo | Significado |
|---|---|
| event_time | Quando o evento ocorreu, se conhecido |
| observed_at | Quando o analista/fonte observou |
| reported_at | Quando foi reportado ao time |

Exemplo:

```json
{
  "event_id": "evt-010",
  "event_time": "2026-12-18T09:00:00Z",
  "observed_at": "2026-12-18T09:05:00Z",
  "reported_at": "2026-12-18T09:20:00Z",
  "note": "The DNS event may have happened earlier; observation is based on collection time."
}
```

### 15.5.6 Erros de timeline

- misturar fusos horarios;
- ordenar por hora de coleta e chamar de hora do evento;
- usar horario local sem indicar timezone;
- preencher lacunas com suposicao;
- ignorar atraso de fonte.

---

## 15.6 Grafos de relacionamento

Grafos ajudam a ver conexoes, mas tambem podem enganar. Um grafo bonito nao e prova.

### 15.6.1 Quando usar grafos

Use grafos quando houver:

- muitos relacionamentos entre entidades;
- necessidade de ver pivots;
- investigacao de infraestrutura;
- campanha com multiplos dominios/ativos;
- analise de propagacao.

Evite grafo quando:

- a lista e pequena e uma tabela resolve;
- os relacionamentos sao especulativos;
- o grafo induz conclusao de "rede criminosa" sem evidencia.

### 15.6.2 Exemplo Mermaid de grafo

```mermaid
graph TD
    A[domain: login-example.example] -->|resolves_to| B[ip: 203.0.113.10]
    A -->|uses_certificate| C[cert: 9f2a...]
    A -->|mentioned_in| D[ticket: SUP-4421]
    E[domain: login-example.support] -->|similar_to| A
    E -->|resolves_to| F[ip: 203.0.113.20]
    D -->|reported_by| G[customer complaints]
```

### 15.6.3 Como ler esse grafo

O que ele mostra:

- dois dominios semelhantes;
- cada dominio resolve para IP diferente;
- um dominio tem ticket associado.

O que ele nao prova:

- mesmo operador;
- mesma campanha;
- mesmo pais de origem;
- intenção criminosa alem da evidencia coletada.

### 15.6.4 Boas praticas de grafo

- rotular tipo de relacao nas arestas;
- incluir data de observacao nas propriedades;
- usar cores/formas apenas com legenda;
- limitar numero de nos por visualizacao;
- separar fatos de hipoteses.

### 15.6.5 Grafo de fatos e hipoteses

```mermaid
graph LR
    subgraph Evidence
        D1[domain A] -->|resolves_to| IP1[ip X]
        D2[domain B] -->|similar_name| D1
    end

    subgraph Hypothesis
        D1 -. possible same campaign .-> D2
    end
```

Aresta tracejada indica hipotese. Aresta solida indica evidencia observada.

### 15.6.6 Tabela de propriedades do no

| No | Tipo | Valor | Primeira vez visto | Ultima vez visto | Confianca |
|---|---|---|---|---|---|
| n1 | domain | login-example.example | 2026-12-18T09:00:00Z | 2026-12-18T10:00:00Z | high |
| n2 | ip | 203.0.113.10 | 2026-12-18T09:00:00Z | 2026-12-18T10:00:00Z | high |
| n3 | ticket | SUP-4421 | 2026-12-18T09:20:00Z | 2026-12-18T09:20:00Z | high |
| n4 | domain | login-example.support | 2026-12-18T09:30:00Z | 2026-12-18T09:30:00Z | medium |

---

## 15.7 Scoring de confianca e hipoteses

Confianca nao e sentimento. E uma avaliacao baseada em fonte, corroboracao e consistencia.

### 15.7.1 Modelo simples de confianca

| Nivel | Definicao | Criterio |
|---|---|---|
| Confirmado | observado diretamente em fonte confiavel | log interno, DNS publico verificado |
| Alto | forte corroboracao | 2+ fontes independentes |
| Medio | plausivel, mas incompleto | 1 fonte boa ou sinais parciais |
| Baixo | fragil | fonte unica fraca |
| Especulativo | hipotese | sem corroboracao suficiente |

### 15.7.2 Componentes do score

```text
score = procedencia + corroboracao + atualidade + consistencia - conflito
```

Exemplo de rubrica:

| Componente | 0 | 1 | 2 |
|---|---:|---:|---:|
| Procedencia | desconhecida | conhecida | auditavel |
| Corroboracao | nenhuma | parcial | independente |
| Atualidade | antiga | recente | atual |
| Consistencia | conflita | neutra | consistente |

### 15.7.3 Aplicando a rubrica

```json
{
  "finding_id": "F-015-001",
  "statement": "The domain login-example.example was used in a phishing attempt against customers.",
  "provenance": 2,
  "corroboration": 2,
  "freshness": 2,
  "consistency": 2,
  "conflict_penalty": 0,
  "confidence": "high",
  "evidence_ids": ["rec-001", "rec-003", "rec-004"]
}
```

### 15.7.4 Hipoteses alternativas

Toda analise relevante deve considerar explicacoes alternativas.

```markdown
## Finding
Domain appears to impersonate the brand.

## Primary hypothesis
The domain was created for phishing.

## Alternative hypotheses
- Defensive registration by a third party.
- Legitimate domain owned by partner.
- Parked domain with coincidental name.

## Why alternatives were rejected or kept
- No partner ownership found in authorized inventory.
- Public page imitates login flow.
- Customer complaints occurred after domain became active.
```

### 15.7.5 Linguagem de confianca

| Evitar | Preferir |
|---|---|
| "Com certeza foi o grupo X" | "Os indicadores sao consistentes com..." |
| "Todos os dados foram vazados" | "Ha indicio de exposicao; escopo ainda nao confirmado" |
| "Conta falsa" | "Conta com sinais de impersonacao" |
| "Ataque confirmado" | "Atividade suspeita confirmada por..." |

### 15.7.6 Regra para conclusoes

```text
Conclusao forte exige evidencia forte.
Quando a evidencia e fraca, a linguagem deve ser fraca.
```

---

## 15.8 Falsos positivos e vieses analiticos

OSINT e vulneravel a vies porque os dados sao incompletos e ruidosos.

### 15.8.1 Vieses comuns

| Vies | Descricao | Mitigacao |
|---|---|---|
| Confirmacao | buscar apenas o que confirma a teoria | testar hipotese alternativa |
| Ancoragem | fixar no primeiro dado | revisar cronologia completa |
| Disponibilidade | superestimar casos recentes | usar base historica |
| Atribuicao | culpar ator conhecido sem prova | exigir evidencia tecnica |
| Automacao | confiar demais na ferramenta | revisao humana |
| Sobreajuste | conectar pontos fracos | exigir corroboracao |

### 15.8.2 Falsos positivos comuns

```text
- dominios de typo sem conteudo malicioso;
- homonimos em redes sociais;
- infraestrutura compartilhada;
- mencoes antigas republicadas;
- indicador reutilizado em contexto legitimo;
- captura de tela fora de contexto.
```

### 15.8.3 Checklist anti-falso positivo

```text
[ ] O ativo realmente pertence ao alvo/escopo?
[ ] Existe outra explicacao simples?
[ ] O dado e atual?
[ ] A fonte e independente?
[ ] O identificador e forte ou fraco?
[ ] A conclusao pode prejudicar alguem se estiver errada?
[ ] Um segundo analista revisou?
```

### 15.8.4 Exemplo de ambiguidade

```text
Nome encontrado: "Acme Security"
Contexto: existem 3 empresas com nome semelhante em paises diferentes.

Conclusao errada: todas sao a mesma entidade.
Conclusao correta: tratar como entidades separadas ate haver evidencia de vinculo.
```

### 15.8.5 Politica de erro

Quando um falso positivo pode causar dano (bloqueio indevido, acusacao, exposicao de pessoa), o nivel de evidencia deve ser maior.

| Impacto da decisao | Evidencia minima |
|---|---|
| Nota interna | media |
| Bloqueio temporario | alta |
| Takedown | alta |
| Comunicacao externa | alta e revisada |
| Acao contra pessoa | muito alta e base legal |

---

## 15.9 Visualizacao responsavel

Visualizacao serve para esclarecer, nao para impressionar. O visual deve preservar incerteza e contexto.

### 15.9.1 Principios

- mostrar fonte e data;
- evitar excesso de nos/cores;
- destacar o que e fato vs hipotese;
- nao usar icones alarmistas para dados fracos;
- manter legenda;
- permitir leitura em texto (acessibilidade).

### 15.9.2 Escolha de visual

| Pergunta | Visual recomendado |
|---|---|
| O que mudou ao longo do tempo? | Timeline |
| Quem se conecta com quem? | Grafo |
| Quantos ativos por categoria? | Tabela/barra simples |
| Quais evidencias suportam o achado? | Tabela de rastreabilidade |
| Qual o estado do caso? | Quadro de status |

### 15.9.3 Exemplo de quadro de status

| Achado | Severidade | Confianca | Status | Owner | Proxima acao |
|---|---|---|---|---|---|
| Dominio suspeito | Alta | Alta | Em mitigacao | SOC | acompanhar takedown |
| Conta de impersonacao | Media | Media | Em analise | Brand team | validar propriedade |
| Menção antiga | Baixa | Baixa | Encerrado | OSINT | manter registro |

### 15.9.4 Exemplo de matriz de risco

```mermaid
quadrantChart
    title Priorizacao de achados
    x-axis Baixa confianca --> Alta confianca
    y-axis Baixo impacto --> Alto impacto
    quadrant-1 Priorizar agora
    quadrant-2 Validar com urgencia
    quadrant-3 Monitorar
    quadrant-4 Investigar
    Dominio phishing: [0.9, 0.9]
    Conta suspeita: [0.5, 0.6]
    Mencao antiga: [0.2, 0.2]
    Nome parecido: [0.3, 0.7]
```

### 15.9.5 Visualizacao para nao tecnicos

Para executivos, prefira resumo:

```text
O que aconteceu: dominio publico imitava login da marca.
Quao certo estamos: alta confianca, corroborado por DNS, pagina e tickets.
Impacto: clientes poderiam fornecer credenciais.
Acao tomada: bloqueio interno e pedido de takedown.
O que falta: confirmar tempo total de exposicao.
```

### 15.9.6 Armadilhas visuais

- grafo com centenas de nos ilegiveis;
- timeline sem timezone;
- pizza chart para poucos valores criticos;
- mapa sem fonte/escala;
- dashboard sem link para evidencia.

---

## 15.10 Revisao por pares e controle de qualidade

Analise OSINT melhora quando outra pessoa tenta quebrar a conclusao.

### 15.10.1 Objetivos da revisao

- encontrar erro de fato;
- detectar vies;
- testar explicacoes alternativas;
- verificar rastreabilidade;
- confirmar linguagem proporcional;
- proteger privacidade.

### 15.10.2 Checklist de revisao por pares

```text
[ ] A pergunta original foi respondida?
[ ] Cada conclusao tem evidencia?
[ ] As evidencias tem IDs e fontes?
[ ] Existem hipoteses alternativas?
[ ] A confianca esta calibrada?
[ ] Ha dados pessoais desnecessarios?
[ ] O texto pode ser mal interpretado como acusacao?
[ ] O relatorio permite reproducao?
[ ] As recomendacoes sao proporcionais?
```

### 15.10.3 Processo de revisao

```mermaid
flowchart TD
    A[Analista produz rascunho] --> B[Revisor verifica evidencias]
    B --> C{Ha lacunas?}
    C -->|Sim| D[Solicitar correcoes]
    D --> A
    C -->|Nao| E[Revisor verifica linguagem e risco]
    E --> F{Pronto para compartilhar?}
    F -->|Nao| D
    F -->|Sim| G[Publicar relatorio interno]
```

### 15.10.4 Comentarios de revisao uteis

Bom comentario:

```text
F-015-002 afirma "mesmo operador" com base apenas em similaridade de nome.
Sugestao: reduzir confianca para baixa e registrar como hipotese.
```

Comentario ruim:

```text
Nao gostei dessa parte.
```

### 15.10.5 Registro de decisoes analiticas

```json
{
  "decision_id": "dec-015-01",
  "case_id": "OSINT-CASE-015",
  "finding_id": "F-015-002",
  "question": "Can we claim same operator?",
  "decision": "No",
  "reason": "Only name similarity observed; no technical overlap.",
  "reviewed_by": "analyst-b",
  "reviewed_at": "2026-12-18T11:30:00Z"
}
```

Esse registro evita que a equipe repita o mesmo erro no futuro.

---

## 15.11 Caso pratico hipotetico: campanha de impersonacao

O caso abaixo e ficticio e autorizado.

### 15.11.1 Cenario

A marca ficticia `acme-payments.example` recebeu dois tickets de clientes sobre paginas de login suspeitas. A equipe precisa correlacionar os sinais.

Dados recebidos:

```csv
record_id,case_id,entity_type,entity_value,source,observed_at,confidence
rec-101,OSINT-CASE-015,domain,acme-payments-login.example,public_dns,2026-12-18T09:00:00Z,high
rec-102,OSINT-CASE-015,domain,acme-payments-support.example,public_dns,2026-12-18T09:10:00Z,high
rec-103,OSINT-CASE-015,ip,203.0.113.10,public_dns,2026-12-18T09:00:00Z,high
rec-104,OSINT-CASE-015,ip,203.0.113.20,public_dns,2026-12-18T09:10:00Z,high
rec-105,OSINT-CASE-015,ticket,SUP-4421,internal_support,2026-12-18T09:20:00Z,high
rec-106,OSINT-CASE-015,ticket,SUP-4422,internal_support,2026-12-18T09:22:00Z,high
```

### 15.11.2 Perguntas de analise

- Os dois dominios fazem parte da mesma campanha?
- Ha evidencia suficiente para bloqueio?
- Podemos atribuir ao mesmo operador?
- Qual a confianca?

### 15.11.3 Correlacao

Observacoes:

- ambos os dominios imitam a marca;
- ambos foram observados no mesmo intervalo;
- ambos geraram tickets;
- cada um resolve para IP diferente.

Correlacao defensiva permitida:

```text
Existe campanha de impersonacao com multiplos dominios semelhantes.
```

Correlacao nao permitida sem mais evidencias:

```text
Um unico ator controla toda a infraestrutura.
```

### 15.11.4 Timeline do caso

```mermaid
timeline
    title OSINT-CASE-015
    2026-12-18T09:00:00Z : DNS do dominio login observado
    2026-12-18T09:10:00Z : DNS do dominio support observado
    2026-12-18T09:20:00Z : Ticket SUP-4421 recebido
    2026-12-18T09:22:00Z : Ticket SUP-4422 recebido
    2026-12-18T09:40:00Z : Revisao por pares concluida
```

### 15.11.5 Grafo do caso

```mermaid
graph TD
    C[case: OSINT-CASE-015] --> D1[domain: acme-payments-login.example]
    C --> D2[domain: acme-payments-support.example]
    D1 --> IP1[ip: 203.0.113.10]
    D2 --> IP2[ip: 203.0.113.20]
    D1 --> T1[ticket: SUP-4421]
    D2 --> T2[ticket: SUP-4422]
    D1 -. similar naming pattern .-> D2
```

### 15.11.6 Tabela de conclusoes

| Conclusao | Confianca | Evidencia | Acao |
|---|---|---|---|
| Dominios imitam a marca | Alta | nomes + paginas publicas + tickets | takedown/bloqueio |
| Ha multiplos dominios na campanha | Alta | dois dominios observados | monitorar variacoes |
| Mesmo operador | Baixa | apenas similaridade | nao afirmar |
| Clientes foram alvo | Media/Alta | tickets internos | alerta ao suporte |

### 15.11.7 Relatorio analitico

```markdown
# Analytical Report - OSINT-CASE-015

## Question
Are the suspicious domains related to the same impersonation campaign?

## Evidence
- rec-101, rec-102: suspicious domains observed by DNS
- rec-105, rec-106: customer support tickets

## Assessment
High confidence that both domains are part of a brand impersonation campaign.
Low confidence that they are operated by the same actor.

## Alternatives considered
- Separate unrelated typo domains.
- Legitimate partner domains.

## Why alternatives were rejected
- No authorized inventory match.
- Similar naming pattern and close timing.
- Customer complaints linked to the domains.

## Recommendations
- Block domains in defensive controls.
- Submit takedown requests.
- Monitor for new similar domains.
- Avoid public attribution claims.
```

### 15.11.8 Licao do caso

O time conseguiu agir defensivamente sem exagerar na conclusao. Bloquear domínios maliciosos e justificar tecnicamente e diferente de atribuir autoria.

---

## 15.12 Rastreabilidade e documentacao

Analise sem rastreabilidade vira opiniao. Rastreabilidade permite auditoria, defesa e aprendizado.

### 15.12.1 Cadeia de rastreabilidade

```text
Pergunta
  -> coleta
    -> registro normalizado
      -> evidencia
        -> correlacao
          -> achado
            -> decisao
              -> acao
```

### 15.12.2 Modelo de achado

```yaml
finding_id: "F-015-001"
case_id: "OSINT-CASE-015"
question: "Is the domain part of an impersonation campaign?"
statement: "The domain imitates the brand and is associated with customer complaints."
confidence: "high"
status: "validated"
evidence_ids:
  - "rec-101"
  - "rec-105"
alternatives_considered:
  - "legitimate partner domain"
  - "unrelated typo domain"
reviewed_by: "analyst-b"
reviewed_at: "2026-12-18T09:40:00Z"
recommended_action: "block and takedown"
```

### 15.12.3 Matriz de rastreabilidade

| Finding | Evidence IDs | Fonte | Analista | Revisor | Decisao |
|---|---|---|---|---|---|
| F-015-001 | rec-101, rec-105 | DNS, suporte | analyst-a | analyst-b | bloquear |
| F-015-002 | rec-102, rec-106 | DNS, suporte | analyst-a | analyst-b | bloquear |
| F-015-003 | rec-101, rec-102 | DNS | analyst-a | analyst-b | nao atribuir |

### 15.12.4 O que guardar

- dados normalizados;
- relatorio de dedupe;
- timeline;
- grafo exportado;
- decisoes de revisao;
- relatorio final;
- manifesto de execucao.

### 15.12.5 O que nao guardar

- PII desnecessaria;
- material bruto sensivel sem base legal;
- capturas sem redacao;
- anotacoes especulativas em canal informal como se fossem evidencia.

---

## 15.13 Checklist operacional

### 15.13.1 Antes de analisar

```text
[ ] Os dados estao normalizados?
[ ] O escopo do caso esta claro?
[ ] Existe identificador unico por registro?
[ ] As fontes estao registradas?
[ ] Os timestamps estao em formato consistente?
```

### 15.13.2 Durante a correlacao

```text
[ ] Cada relacao tem evidencia?
[ ] Estou separando fato e hipotese?
[ ] Existem explicacoes alternativas?
[ ] O merge de entidades e seguro?
[ ] O grafo esta legivel?
[ ] A timeline mostra lacunas?
```

### 15.13.3 Antes de publicar

```text
[ ] A confianca esta calibrada?
[ ] O texto evita acusacao sem prova?
[ ] Dados pessoais foram minimizados?
[ ] As visualizacoes tem legenda e contexto?
[ ] Um par revisou o material?
[ ] As recomendacoes sao acionaveis?
```

### 15.13.4 Perguntas finais

```text
Se outro analista receber apenas este relatorio, ele consegue:
- entender a pergunta?
- ver as evidencias?
- reproduzir a correlacao?
- entender os limites?
- executar a recomendacao?
```

---

## 15.14 Exercicios praticos

### Exercicio 1 — Dedupe

Voce recebeu estes registros:

```csv
entity_value,source,observed_at
Example.com,public_dns,2026-12-18T09:00:00Z
example.com,public_dns,2026-12-18T09:00:00Z
example.com,public_tls,2026-12-18T09:05:00Z
```

Quais sao duplicatas? Quais devem ser mantidos para historico?

### Exercicio 2 — Timeline

Monte uma timeline em CSV com os eventos:

- certificado observado as 08:00Z;
- DNS observado as 08:10Z;
- ticket aberto as 08:30Z;
- bloqueio aplicado as 09:00Z.

### Exercicio 3 — Grafo

Crie um grafo Mermaid com:

- um dominio;
- um IP;
- um ticket;
- uma relacao de hipotese entre dois dominios.

Use aresta tracejada para hipotese.

### Exercicio 4 — Confidence scoring

Um achado tem procedencia boa, uma fonte independente, dado atual e nenhuma contradicao. Qual nivel de confianca voce daria? Justifique.

### Exercicio 5 — Hipotese alternativa

O dominio `acme-help.example` parece phishing. Liste 3 hipoteses alternativas antes de concluir.

### Exercicio 6 — Revisao por pares

Revise a frase:

```text
"Os dois dominios usam nomes parecidos, entao sao do mesmo criminoso."
```

Reescreva com linguagem proporcional.

### Exercicio 7 — Tabela de rastreabilidade

Crie uma tabela com colunas:

- finding_id
- statement
- confidence
- evidence_ids
- reviewer
- action

Preencha com um caso ficticio.

---

## 15.15 Resumo do capitulo

- Analise OSINT transforma dados em decisao, desde que preserve evidencia e incerteza.
- Normalizacao e dedupe evitam inflar resultados e criar entidades falsas.
- Correlacao precisa de relacionamento tipado e evidencias.
- Timelines mostram sequencia e lacunas; grafos mostram conexoes.
- Confidence scoring deve ser baseado em procedencia, corroboracao e consistencia.
- Falsos positivos e vieses sao riscos reais; revisao por pares reduz erro.
- Visualizacoes devem esclarecer sem exagerar.
- Rastreabilidade liga pergunta, evidencia, conclusao e acao.

---

## 15.16 Referencias e leituras recomendadas

- Heuer, Richards J. *Psychology of Intelligence Analysis*.
- Heuer, Richards J. e Pherson, Randolph. *Structured Analytic Techniques for Intelligence Analysis*.
- NIST SP 800-61, *Computer Security Incident Handling Guide*.
- NIST SP 800-86, *Guide to Integrating Forensic Techniques into Incident Response*.
- MITRE ATT&CK, para modelagem de comportamento e contexto defensivo.
- Diamond Model of Intrusion Analysis, para correlacao de eventos e infraestrutura.
- OWASP Threat Modeling e materiais de logging/observabilidade para rastreabilidade.

Use essas referencias como base metodologica. Em contexto real, adapte para politica interna, requisitos legais e autorizacao do caso.

---

## 15.17 Glossario rapido

| Termo | Definicao |
|---|---|
| Correlacao | Ligacao entre entidades baseada em evidencia |
| Dedupe | Processo de identificar e tratar duplicatas |
| Entidade | Objeto analisado, como dominio, IP, conta ou ticket |
| Aresta | Relacao entre dois nos em um grafo |
| Timeline | Sequencia temporal de eventos |
| Confianca | Grau de suporte da evidencia para uma afirmacao |
| Falso positivo | Resultado incorretamente classificado como relevante |
| Hipotese alternativa | Explicacao diferente para o mesmo conjunto de dados |
| Rastreabilidade | Capacidade de ligar conclusao a evidencias e fontes |
| Revisao por pares | Validacao independente por outro analista |
