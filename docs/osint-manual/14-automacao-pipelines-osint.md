---
layout: default
title: "14-automacao-pipelines-osint"
---

# Capitulo 14 — Automacao e Pipelines OSINT

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Projetar pipelines OSINT reproduziveis para coleta, normalizacao e analise defensiva.
- Separar coleta, enriquecimento, validacao e armazenamento em etapas auditaveis.
- Implementar scripts seguros em Python e Bash para parsing e normalizacao de dados.
- Aplicar rate limiting, retries controlados e backoff para evitar abuso de fontes.
- Usar logs estruturados para rastrear execucoes, erros e decisoes.
- Garantir idempotencia para reprocessar dados sem duplicar resultados.
- Tratar erros de rede, formato e dados incompletos sem perder evidencias.
- Definir controles de observabilidade, versionamento e reproducibilidade.
- Proteger segredos, dados sensiveis e limites de autorizacao em automacoes.
- Avaliar quando automatizar e quando manter revisao humana obrigatoria.

---

## 14.1 Por que automatizar OSINT

OSINT manual funciona para casos pequenos, mas falha quando o volume cresce. Um analista pode consultar alguns dominios manualmente; nao consegue monitorar centenas de ativos, revisar mudancas diarias e manter trilha de auditoria consistente sem automacao.

Automacao nao e "coletar mais". E coletar melhor, com menos erro e mais controle.

### 14.1.1 Beneficios reais

| Beneficio | Sem automacao | Com pipeline |
|---|---|---|
| Reprodutibilidade | Depende da memoria do analista | Etapas versionadas e repetiveis |
| Escala | Poucos ativos | Centenas de ativos com mesmo criterio |
| Rastreabilidade | Logs dispersos | Execucao com IDs e timestamps |
| Qualidade | Erros de copia/cola | Validacao e normalizacao |
| Tempo | Retrabalho | Reprocessamento controlado |
| Defesa | Reacao tardia | Deteccao de mudancas |

### 14.1.2 Riscos da automacao mal feita

Automacao sem limites cria problemas:

```text
- sobrecarga em fontes publicas;
- bloqueio por comportamento abusivo;
- coleta de dados fora de escopo;
- duplicacao de registros;
- perda de contexto;
- falsos positivos em massa;
- vazamento de segredos em logs;
- decisoes automaticas sem revisao humana.
```

### 14.1.3 Principio central

```text
Automatize o trabalho repetitivo.
Nao automatize julgamento etico, legal ou conclusoes de alto impacto sem revisao.
```

### 14.1.4 O que pode ser automatizado com seguranca

- normalizacao de dominios, URLs e timestamps;
- coleta de metadados de ativos autorizados;
- parsing de respostas JSON/CSV;
- deduplicacao de indicadores;
- geracao de relatorios de inventario;
- verificacao de mudancas em listas aprovadas;
- enriquecimento com fontes internas autorizadas;
- alertas para revisao humana.

### 14.1.5 O que exige cuidado

- qualquer coleta que toque dados pessoais;
- consultas em fontes com termos restritivos;
- classificacao automatica de pessoas;
- atribuicao de identidade;
- acoes de bloqueio sem confirmacao;
- scraping agressivo ou nao autorizado.

---

## 14.2 Arquitetura de um pipeline OSINT

Um pipeline bom tem etapas pequenas e observaveis. Cada etapa recebe entrada definida, produz saida definida e deixa log.

### 14.2.1 Visao geral

```text
+-----------+   +-----------+   +------------+   +-----------+   +-----------+
|  Input    |-->|  Collect  |-->| Normalize  |-->| Enrich    |-->|  Store    |
| (scope)   |   | (raw)     |   | (clean)    |   | (context) |   | (curated) |
+-----------+   +-----------+   +------------+   +-----------+   +-----------+
      |               |               |                |               |
      v               v               v                v               v
   config          raw logs      validation        scoring         report
```

### 14.2.2 Camadas

| Camada | Responsabilidade | Exemplo de artefato |
|---|---|---|
| Scope | Definir ativos autorizados | `scope.yaml` |
| Collect | Obter dados brutos | `raw/dns_2026-12-18.json` |
| Normalize | Padronizar campos | `normalized/assets.jsonl` |
| Validate | Rejeitar dados invalidos | `reports/validation.json` |
| Enrich | Adicionar contexto seguro | `enriched/assets.jsonl` |
| Analyze | Correlacionar e priorizar | `analysis/findings.json` |
| Report | Entregar resultado | `report.md` |
| Observe | Medir execucao | `logs/pipeline.log` |

### 14.2.3 Separacao de diretorios

```text
osint-pipeline/
  config/
    scope.yaml
    settings.example.env
  data/
    raw/
    normalized/
    enriched/
    reports/
  logs/
  scripts/
    collect_dns.py
    normalize_assets.py
    run_pipeline.sh
  tests/
    fixtures/
  docs/
    runbook.md
```

### 14.2.4 Contrato de dados

Cada etapa deve ter contrato simples:

```yaml
record:
  required:
    - asset
    - source
    - collected_at
    - case_id
  optional:
    - confidence
    - notes
    - tags
  rules:
    asset: "non-empty string"
    collected_at: "ISO-8601 UTC"
    source: "known source name"
```

### 14.2.5 Regra de ouro de pipeline

```text
Se voce nao consegue reexecutar a etapa e obter resultado equivalente,
o pipeline nao e confiavel.
```

---

## 14.3 Planejamento antes do codigo

Automacao comeca com escopo, nao com script.

### 14.3.1 Perguntas de planejamento

- Qual pergunta de inteligencia o pipeline responde?
- Quais ativos estao autorizados?
- Quais fontes serao consultadas?
- Qual a frequencia aceitavel?
- Qual o custo de erro?
- Onde os dados serao armazenados?
- Quem pode acessar os resultados?
- Quanto tempo os dados serao retidos?
- Como detectar falhas?
- Como desligar o pipeline rapidamente?

### 14.3.2 Documento de escopo

```yaml
pipeline:
  name: "authorized-asset-inventory"
  case_id: "OSINT-PIPE-001"
  owner: "security-team"
  purpose: "Track public DNS records for authorized corporate domains"
  schedule: "daily"
  authorized_assets:
    - "example.com"
    - "example.org"
  sources:
    - "internal_dns_snapshot"
    - "public_ct_log_export"
  forbidden:
    - "credential testing"
    - "unauthenticated scanning of third-party systems"
    - "collection outside authorized assets"
  retention_days: 30
  reviewers:
    - "security-analyst"
```

### 14.3.3 Definicao de pronto

Um pipeline OSINT esta pronto quando:

- roda em ambiente limpo;
- possui configuracao de exemplo;
- valida entradas;
- produz logs;
- lida com erro esperado;
- nao duplica saidas em reexecucao;
- tem runbook de operacao;
- tem limites de taxa;
- tem owner e aprovacao.

### 14.3.4 Niveis de automacao

| Nivel | Descricao | Uso recomendado |
|---|---|---|
| 0 | Manual | Caso unico, baixo volume |
| 1 | Script assistido | Parsing e normalizacao |
| 2 | Pipeline agendado | Inventario autorizado recorrente |
| 3 | Pipeline com alertas | Mudancas em ativos criticos |
| 4 | Resposta automatica | Apenas com alto controle e aprovacao |

Para OSINT sensivel, nivel 4 raramente e apropriado sem revisao humana.

---

## 14.4 Coleta segura e rate limiting

Coleta automatizada precisa respeitar limites tecnicos e legais. O objetivo e ser confiavel, nao agressivo.

### 14.4.1 Regras de coleta

- consulte apenas fontes autorizadas ou publicas permitidas;
- respeite termos de uso e robots/policies aplicaveis;
- use intervalos entre requisicoes;
- identifique o cliente de forma adequada quando apropriado;
- cacheie respostas quando permitido;
- evite paralelismo excessivo;
- interrompa em erro sistematico.

### 14.4.2 Estrategia de rate limit

```text
Taxa base: 1 requisicao por segundo
Burst: 5 requisicoes
Backoff: exponencial com jitter
Max retries: 3
Timeout: 10s
```

### 14.4.3 Exemplo Python com limite e retry

```python
#!/usr/bin/env python3
"""Safe HTTP JSON collector with rate limiting and retries.

This example is for authorized/public endpoints only.
"""

from __future__ import annotations

import json
import logging
import time
import urllib.error
import urllib.request
from dataclasses import dataclass
from typing import Any

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)
LOGGER = logging.getLogger("collector")


@dataclass
class FetchConfig:
    timeout_seconds: int = 10
    max_retries: int = 3
    base_delay_seconds: float = 1.0
    max_backoff_seconds: float = 8.0
    min_interval_seconds: float = 1.0


class RateLimiter:
    def __init__(self, min_interval_seconds: float) -> None:
        self.min_interval_seconds = min_interval_seconds
        self._last_request_at = 0.0

    def wait(self) -> None:
        now = time.monotonic()
        elapsed = now - self._last_request_at
        remaining = self.min_interval_seconds - elapsed
        if remaining > 0:
            time.sleep(remaining)
        self._last_request_at = time.monotonic()


def fetch_json(url: str, config: FetchConfig) -> dict[str, Any]:
    limiter = RateLimiter(config.min_interval_seconds)
    headers = {
        "User-Agent": "OSINT-Training-Pipeline/1.0 (authorized use)",
        "Accept": "application/json",
    }

    for attempt in range(1, config.max_retries + 1):
        limiter.wait()
        request = urllib.request.Request(url, headers=headers, method="GET")
        try:
            with urllib.request.urlopen(request, timeout=config.timeout_seconds) as response:
                body = response.read().decode("utf-8")
                data = json.loads(body)
                if not isinstance(data, dict):
                    raise ValueError("expected JSON object")
                LOGGER.info("fetch_success url=%s attempt=%s", url, attempt)
                return data
        except (urllib.error.URLError, TimeoutError, ValueError, json.JSONDecodeError) as exc:
            LOGGER.warning("fetch_failed url=%s attempt=%s error=%s", url, attempt, exc)
            if attempt == config.max_retries:
                raise
            backoff = min(config.max_backoff_seconds, config.base_delay_seconds * (2 ** (attempt - 1)))
            time.sleep(backoff)

    raise RuntimeError("unreachable")


if __name__ == "__main__":
    sample_url = "https://example.com/api/public-metadata.json"
    result = fetch_json(sample_url, FetchConfig())
    print(json.dumps(result, indent=2, ensure_ascii=False))
```

O exemplo usa endpoint ficticio e coleta autorizada/publica. Nao use esse padrao para martelar servicos ou contornar limites.

### 14.4.4 O que nao fazer

```python
# BAD EXAMPLE - DO NOT USE
# - no timeout
# - infinite retries
# - no rate limit
# - ignores errors
while True:
    data = urllib.request.urlopen(url).read()
    save(data)
```

### 14.4.5 Politica de timeout

| Operacao | Timeout sugerido | Motivo |
|---|---:|---|
| HTTP metadata | 10s | evita travar worker |
| DNS lookup | 5s | resposta deve ser rapida |
| Arquivo local | N/A | usar limite de tamanho |
| Job batch | 15 min | evitar execucao infinita |

Timeouts evitam fila parada e reduzem custo operacional.

### 14.4.6 Circuit breaker simples

Quando uma fonte falha repetidamente, pare de insistir.

```text
Se 5 falhas consecutivas ocorrerem:
  - marcar fonte como degradada
  - registrar incidente
  - parar novas tentativas por 30 minutos
  - continuar com outras fontes
```

Isso protege a fonte e o pipeline.

---

## 14.5 Parsing e normalizacao

Dados OSINT chegam em formatos diferentes. Sem normalizacao, a correlacao falha.

### 14.5.1 Problemas comuns

- datas em formatos diferentes;
- dominios com maiusculas e ponto final;
- URLs com espaços ou parametros inuteis;
- campos ausentes;
- codificacao inconsistente;
- duplicatas com pequenas variacoes.

### 14.5.2 Regras de normalizacao

| Campo | Regra | Exemplo |
|---|---|---|
| domain | lowercase, trim, remove trailing dot | `Example.COM.` -> `example.com` |
| url | trim, validar esquema | ` https://EXAMPLE.com ` -> `https://example.com` |
| timestamp | UTC ISO-8601 | `2026-12-18 10:00` -> `2026-12-18T10:00:00Z` |
| email | lowercase, mask when needed | `A@EXAMPLE.com` -> `a@example.com` |
| tag | lowercase, hyphen | `Brand Abuse` -> `brand-abuse` |

### 14.5.3 Exemplo Python de normalizacao

```python
#!/usr/bin/env python3
"""Normalize OSINT asset records from JSON Lines input."""

from __future__ import annotations

import argparse
import json
import re
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

DOMAIN_RE = re.compile(r"^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,}$")
ALLOWED_SOURCES = {"dns_snapshot", "ct_export", "licensed_feed", "manual_review"}


def utc_now_iso() -> str:
    return datetime.now(timezone.utc).replace(microsecond=0).isoformat().replace("+00:00", "Z")


def normalize_domain(value: str) -> str:
    domain = value.strip().lower().rstrip(".")
    if not DOMAIN_RE.match(domain):
        raise ValueError(f"invalid domain: {value!r}")
    return domain


def normalize_timestamp(value: str) -> str:
    raw = value.strip()
    if raw.endswith("Z"):
        raw = raw[:-1] + "+00:00"
    parsed = datetime.fromisoformat(raw)
    return parsed.astimezone(timezone.utc).replace(microsecond=0).isoformat().replace("+00:00", "Z")


def normalize_record(record: dict[str, Any], case_id: str) -> dict[str, Any]:
    source = str(record.get("source", "")).strip().lower()
    if source not in ALLOWED_SOURCES:
        raise ValueError(f"unsupported source: {source!r}")

    asset = normalize_domain(str(record.get("asset", "")))
    collected_at = normalize_timestamp(str(record.get("collected_at", "")))
    confidence = str(record.get("confidence", "medium")).strip().lower()
    if confidence not in {"low", "medium", "high"}:
        raise ValueError(f"invalid confidence: {confidence!r}")

    return {
        "case_id": case_id,
        "asset": asset,
        "source": source,
        "collected_at": collected_at,
        "confidence": confidence,
        "tags": sorted({str(tag).strip().lower() for tag in record.get("tags", []) if str(tag).strip()}),
        "normalized_at": utc_now_iso(),
    }


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", required=True)
    parser.add_argument("--output", required=True)
    parser.add_argument("--case-id", required=True)
    parser.add_argument("--rejects", required=True)
    args = parser.parse_args()

    input_path = Path(args.input)
    output_path = Path(args.output)
    rejects_path = Path(args.rejects)
    output_path.parent.mkdir(parents=True, exist_ok=True)
    rejects_path.parent.mkdir(parents=True, exist_ok=True)

    accepted = 0
    rejected = 0
    with input_path.open("r", encoding="utf-8") as src, output_path.open("w", encoding="utf-8") as dst, rejects_path.open(
        "w", encoding="utf-8"
    ) as reject_dst:
        for line_number, line in enumerate(src, start=1):
            if not line.strip():
                continue
            try:
                record = json.loads(line)
                if not isinstance(record, dict):
                    raise ValueError("record must be a JSON object")
                normalized = normalize_record(record, case_id=args.case_id)
                dst.write(json.dumps(normalized, ensure_ascii=False) + "\n")
                accepted += 1
            except Exception as exc:  # noqa: BLE001 - reject file must capture any bad record
                rejected += 1
                reject_dst.write(
                    json.dumps(
                        {
                            "line_number": line_number,
                            "error": str(exc),
                            "raw": line.rstrip("\n"),
                        },
                        ensure_ascii=False,
                    )
                    + "\n"
                )

    print(json.dumps({"accepted": accepted, "rejected": rejected}, ensure_ascii=False))
    return 0 if accepted > 0 else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

### 14.5.4 Como executar com dados ficticios

```bash
cat > /tmp/assets.jsonl <<'JSONL'
{"asset":"Example.COM.","source":"dns_snapshot","collected_at":"2026-12-18T10:00:00Z","tags":["Brand","Inventory"]}
{"asset":"bad domain","source":"dns_snapshot","collected_at":"2026-12-18T10:00:00Z"}
JSONL

python3 normalize_assets.py \
  --input /tmp/assets.jsonl \
  --output /tmp/assets.normalized.jsonl \
  --rejects /tmp/assets.rejected.jsonl \
  --case-id OSINT-PIPE-001
```

### 14.5.5 Saida esperada

```text
{"accepted": 1, "rejected": 1}
```

### 14.5.6 Beneficio da rejeicao explicita

Nao descarte silenciosamente. Rejeicoes sao sinais:

- fonte mudou formato;
- campo obrigatorio ausente;
- dado suspeito;
- bug no parser;
- tentativa de inserir dado fora de escopo.

---

## 14.6 Idempotencia e reprocessamento

Pipelines falham. Rede cai, API muda, disco enche. A propriedade mais importante para recuperar com seguranca e idempotencia.

### 14.6.1 Definicao pratica

Uma etapa idempotente pode ser executada mais de uma vez com a mesma entrada e produz o mesmo resultado final, sem duplicar registros.

### 14.6.2 Fontes de duplicacao

- job agendado executou duas vezes;
- retry apos timeout;
- reprocessamento manual;
- mesma fonte enviada em arquivos diferentes;
- mudanca de ordem de campos.

### 14.6.3 Chave de deduplicacao

Defina uma chave de negocio:

```text
case_id + asset + source + observed_date
```

Ou uma chave tecnica:

```text
sha256(canonical_json(record))
```

### 14.6.4 Exemplo Python de dedupe

```python
#!/usr/bin/env python3
"""Idempotent JSONL deduplication by canonical content hash."""

from __future__ import annotations

import argparse
import hashlib
import json
from pathlib import Path


def canonical_hash(record: dict) -> str:
    canonical = json.dumps(record, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return hashlib.sha256(canonical.encode("utf-8")).hexdigest()


def main() -> int:
    parser = argparse.ArgumentParser()
    parser.add_argument("--input", required=True)
    parser.add_argument("--output", required=True)
    parser.add_argument("--seen-db", required=True)
    args = parser.parse_args()

    seen_path = Path(args.seen_db)
    seen_path.parent.mkdir(parents=True, exist_ok=True)
    seen = set()
    if seen_path.exists():
        seen = {line.strip() for line in seen_path.read_text(encoding="utf-8").splitlines() if line.strip()}

    input_path = Path(args.input)
    output_path = Path(args.output)
    output_path.parent.mkdir(parents=True, exist_ok=True)

    written = 0
    skipped = 0
    with input_path.open("r", encoding="utf-8") as src, output_path.open("a", encoding="utf-8") as dst:
        for line in src:
            if not line.strip():
                continue
            record = json.loads(line)
            digest = canonical_hash(record)
            if digest in seen:
                skipped += 1
                continue
            seen.add(digest)
            dst.write(json.dumps(record, ensure_ascii=False) + "\n")
            written += 1

    seen_path.write_text("\n".join(sorted(seen)) + "\n", encoding="utf-8")
    print(json.dumps({"written": written, "skipped": skipped, "seen_total": len(seen)}))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 14.6.5 Estrategias idempotentes

| Estrategia | Como funciona | Bom para |
|---|---|---|
| Sobrescrever saida | Gera arquivo novo e substitui atomicamente | Relatorios pequenos |
| Upsert por chave | Atualiza registro existente | Banco/warehouse |
| Append com dedupe | So grava hash novo | JSONL simples |
| Checkpoint | Guarda ultimo item processado | Jobs longos |

### 14.6.6 Escrita atomica

Evite arquivo parcialmente escrito.

```python
from pathlib import Path
import os
import tempfile

def atomic_write_text(target: Path, content: str) -> None:
    target.parent.mkdir(parents=True, exist_ok=True)
    fd, temp_name = tempfile.mkstemp(prefix=target.name, dir=str(target.parent))
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.replace(temp_name, target)
    finally:
        if os.path.exists(temp_name):
            os.remove(temp_name)
```

### 14.6.7 Reprocessamento seguro

```text
1. Congelar entrada original.
2. Criar novo diretorio de execucao.
3. Rodar validacao.
4. Comparar com saida anterior.
5. Promover resultado se checks passarem.
6. Registrar versao do codigo e do schema.
```

---

## 14.7 Logs, observabilidade e metricas

Sem logs, voce nao sabe o que o pipeline fez. Sem metricas, voce nao sabe se ele esta piorando.

### 14.7.1 O que logar

- inicio e fim da execucao;
- case_id e run_id;
- versao do pipeline;
- fonte consultada;
- quantidade de itens lidos/aceitos/rejeitados;
- tempo por etapa;
- erros com contexto;
- decisao de retry.

### 14.7.2 O que nao logar

- segredos e tokens;
- credenciais;
- dados pessoais completos;
- conteudo bruto sensivel;
- payloads inteiros sem necessidade.

### 14.7.3 Exemplo de log estruturado

```json
{
  "ts": "2026-12-18T12:00:00Z",
  "level": "INFO",
  "service": "osint-pipeline",
  "run_id": "run-20261218-120000",
  "case_id": "OSINT-PIPE-001",
  "stage": "normalize",
  "event": "stage_completed",
  "accepted": 120,
  "rejected": 3,
  "duration_ms": 842
}
```

### 14.7.4 Exemplo Python de logging

```python
#!/usr/bin/env python3
"""Minimal structured logger for pipeline stages."""

from __future__ import annotations

import json
import sys
from datetime import datetime, timezone
from typing import Any


def log(level: str, event: str, **fields: Any) -> None:
    payload = {
        "ts": datetime.now(timezone.utc).replace(microsecond=0).isoformat().replace("+00:00", "Z"),
        "level": level.upper(),
        "event": event,
        **fields,
    }
    print(json.dumps(payload, ensure_ascii=False), file=sys.stdout)


def main() -> int:
    run_id = "run-20261218-120000"
    log("info", "pipeline_started", run_id=run_id, case_id="OSINT-PIPE-001")
    try:
        log("info", "stage_started", run_id=run_id, stage="normalize")
        # work happens here
        log("info", "stage_completed", run_id=run_id, stage="normalize", accepted=10, rejected=1)
        log("info", "pipeline_completed", run_id=run_id, status="ok")
        return 0
    except Exception as exc:  # noqa: BLE001
        log("error", "pipeline_failed", run_id=run_id, error=str(exc))
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
```

### 14.7.5 Metricas uteis

| Metrica | Por que importa |
|---|---|
| registros lidos | volume de entrada |
| registros aceitos | throughput util |
| registros rejeitados | qualidade da entrada |
| taxa de erro | saude da fonte/codigo |
| duracao por etapa | gargalos |
| retries | instabilidade |
| duplicatas evitadas | eficacia de idempotencia |
| idade do dado | frescor |

### 14.7.6 Alertas operacionais

Alertar quando:

- rejeicao sobe acima do normal;
- fonte fica indisponivel;
- tempo de execucao dobra;
- nenhum registro e coletado;
- volume sobe de forma anormal;
- segredo expira.

### 14.7.7 Runbook minimo

```markdown
# Runbook - authorized-asset-inventory

## Purpose
Normalize authorized DNS and CT exports.

## Inputs
- config/scope.yaml
- data/raw/*.jsonl

## Command
./scripts/run_pipeline.sh OSINT-PIPE-001

## Expected output
- data/normalized/assets.jsonl
- logs/pipeline.log

## Common failures
- invalid domain format: inspect rejects file
- missing input file: confirm collection step
- expired token: rotate secret in secret manager

## Escalation
- security-team on-call
```

---

## 14.8 Orquestracao com Bash

Bash e util para orquestrar etapas pequenas. A regra e manter o Bash simples e mover logica complexa para Python.

### 14.8.1 Script Bash seguro

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
IFS=$'\n\t'

usage() {
  echo "Usage: $0 <case_id>" >&2
}

if [[ $# -ne 1 ]]; then
  usage
  exit 2
fi

CASE_ID="$1"
RUN_ID="run-$(date -u +%Y%m%d-%H%M%S)"
ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
INPUT_FILE="$ROOT_DIR/data/raw/assets.jsonl"
OUTPUT_FILE="$ROOT_DIR/data/normalized/assets.jsonl"
REJECTS_FILE="$ROOT_DIR/data/reports/assets.rejects.jsonl"
LOG_FILE="$ROOT_DIR/logs/pipeline.log"

mkdir -p "$ROOT_DIR/data/normalized" "$ROOT_DIR/data/reports" "$ROOT_DIR/logs"

log() {
  local level="$1"
  local message="$2"
  printf '{"ts":"%s","level":"%s","run_id":"%s","case_id":"%s","message":"%s"}\n' \
    "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$level" "$RUN_ID" "$CASE_ID" "$message" | tee -a "$LOG_FILE"
}

cleanup() {
  local status="$?"
  if [[ $status -ne 0 ]]; then
    log "ERROR" "pipeline_failed"
  fi
  exit "$status"
}
trap cleanup EXIT

if [[ ! -f "$INPUT_FILE" ]]; then
  log "ERROR" "missing_input_file"
  exit 1
fi

log "INFO" "pipeline_started"
python3 "$ROOT_DIR/scripts/normalize_assets.py" \
  --input "$INPUT_FILE" \
  --output "$OUTPUT_FILE" \
  --rejects "$REJECTS_FILE" \
  --case-id "$CASE_ID" | tee -a "$LOG_FILE"
log "INFO" "pipeline_completed"
```

### 14.8.2 Por que esse script e mais seguro

- `set -Eeuo pipefail` falha cedo;
- variaveis sao citadas;
- `CASE_ID` e obrigatorio;
- diretorios sao criados;
- saida e logada;
- `trap` registra falha.

### 14.8.3 O que evitar em Bash

```bash
# BAD EXAMPLE - DO NOT USE
rm -rf $OUTPUT_DIR/*
curl $URL | bash
python script.py && python next.py || true
```

Problemas:

- variavel sem aspas;
- execucao remota cega;
- erro ignorado;
- limpeza perigosa.

### 14.8.4 Execucao local controlada

```bash
chmod +x scripts/run_pipeline.sh
./scripts/run_pipeline.sh OSINT-PIPE-001
```

### 14.8.5 Checklist para scripts shell

```text
[ ] Usa set -Eeuo pipefail?
[ ] Variaveis estao entre aspas?
[ ] Entradas sao validadas?
[ ] Paths sao absolutos ou controlados?
[ ] Logs sao gerados?
[ ] Erros param a execucao?
[ ] Nao ha comandos destrutivos desnecessarios?
[ ] Nao ha segredos hardcoded?
```

---

## 14.9 Validacao, qualidade e contratos

Automacao sem validacao apenas acelera erros.

### 14.9.1 Camadas de validacao

| Camada | Exemplo | Falha |
|---|---|---|
| Sintatica | JSON valido | parse error |
| Estrutural | campo obrigatorio existe | missing field |
| Semantica | dominio valido | invalid asset |
| Negocio | ativo no escopo | out-of-scope |
| Qualidade | timestamp plausivel | future date |

### 14.9.2 Regras de qualidade

```yaml
quality_rules:
  - name: "required_fields"
    severity: "high"
    description: "case_id, asset, source, collected_at must exist"
  - name: "asset_in_scope"
    severity: "critical"
    description: "asset must belong to authorized scope"
  - name: "timestamp_not_future"
    severity: "medium"
    description: "collected_at cannot be in the future"
  - name: "source_known"
    severity: "high"
    description: "source must be in allowlist"
```

### 14.9.3 Validacao de escopo

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Scope:
    case_id: str
    allowed_domains: set[str]

    def allows_asset(self, asset: str) -> bool:
        return any(asset == domain or asset.endswith("." + domain) for domain in self.allowed_domains)


def validate_scope(record: dict, scope: Scope) -> None:
    if record.get("case_id") != scope.case_id:
        raise ValueError("record case_id is outside execution scope")
    asset = str(record.get("asset", "")).lower().strip()
    if not scope.allows_asset(asset):
        raise ValueError(f"asset out of scope: {asset}")
```

### 14.9.4 Quarentena de registros

Nao misture registros invalidos com dados bons.

```text
data/raw/                -> entrada original
data/normalized/         -> registros validos
data/quarantine/         -> registros invalidos
data/reports/quality.json -> resumo
```

### 14.9.5 Politica de falha

| Condicao | Acao |
|---|---|
| 1 registro invalido | rejeitar registro, continuar |
| schema mudou | parar pipeline, abrir incidente |
| fonte fora de escopo | parar e escalar |
| erro de escrita | parar, preservar entrada |
| segredo ausente | parar antes da coleta |

### 14.9.6 Revisao humana

Automacao deve encaminhar para humano quando:

- confianca baixa;
- ativo sensivel;
- impacto alto;
- conflito entre fontes;
- possivel dado pessoal;
- sugestao de denuncia.

---

## 14.10 Seguranca, segredos e compliance

Pipelines OSINT frequentemente tocam dados sensiveis. Seguranca precisa estar no design.

### 14.10.1 Segredos

Boas praticas:

- usar variaveis de ambiente ou secret manager;
- nunca commitar tokens;
- rotacionar chaves;
- limitar permissao por pipeline;
- auditar uso.

Exemplo de `.env.example`:

```env
OSINT_API_BASE_URL=https://api.provider.example
OSINT_API_TOKEN=replace-with-secret-manager-value
OSINT_CASE_ID=OSINT-PIPE-001
```

### 14.10.2 Dados pessoais

Se houver PII:

- coletar minimo;
- mascarar quando possivel;
- criptografar em repouso;
- restringir acesso;
- definir retencao;
- registrar base legal.

### 14.10.3 Exemplo de mascaramento

```python
def mask_email(value: str) -> str:
    email = value.strip().lower()
    if "@" not in email:
        return "[invalid-email]"
    local, domain = email.split("@", 1)
    if len(local) <= 2:
        masked_local = local[0] + "***"
    else:
        masked_local = local[0] + "***" + local[-1]
    return f"{masked_local}@{domain}"
```

### 14.10.4 Controle de acesso

| Papel | Permissao |
|---|---|
| Analista | executar e ler casos autorizados |
| Revisor | aprovar relatorios |
| Admin | gerenciar segredos e infraestrutura |
| Auditor | ler logs e evidencias |

### 14.10.5 Trilhas de auditoria

Cada execucao deve responder:

- quem executou;
- quando executou;
- qual codigo/versao;
- qual escopo;
- quais fontes;
- qual resultado;
- quais erros.

### 14.10.6 Separacao de ambientes

```text
dev  -> dados ficticios
test -> fixtures controladas
prod -> dados autorizados e acesso restrito
```

Nunca testar parser novo diretamente em base sensivel de producao.

---

## 14.11 Workflow pratico de ponta a ponta

Vamos montar um fluxo hipotetico e seguro para inventario de ativos autorizados.

### 14.11.1 Cenario

Uma equipe de seguranca precisa acompanhar mudancas em subdominios publicos de `example.com` e `example.org`. A coleta vem de exportacoes internas autorizadas e de metadados publicos ja obtidos de forma legitima.

### 14.11.2 Entradas

```json
{"asset":"Portal.Example.com","source":"dns_snapshot","collected_at":"2026-12-18T10:00:00Z","tags":["web"]}
{"asset":"api.example.com","source":"ct_export","collected_at":"2026-12-18T10:05:00Z","tags":["api"]}
{"asset":"example.org","source":"dns_snapshot","collected_at":"2026-12-18T10:06:00Z","tags":["root"]}
```

### 14.11.3 Pipeline

```text
scope.yaml
  -> validate scope
  -> normalize assets
  -> dedupe
  -> enrich with internal owner map
  -> generate change report
```

### 14.11.4 Script de enriquecimento seguro

```python
#!/usr/bin/env python3
"""Enrich normalized assets with a local owner map."""

from __future__ import annotations

import json
from pathlib import Path

OWNER_MAP = {
    "portal.example.com": "web-team",
    "api.example.com": "platform-team",
    "example.org": "brand-team",
}


def main() -> int:
    input_path = Path("data/normalized/assets.jsonl")
    output_path = Path("data/enriched/assets.jsonl")
    output_path.parent.mkdir(parents=True, exist_ok=True)

    with input_path.open("r", encoding="utf-8") as src, output_path.open("w", encoding="utf-8") as dst:
        for line in src:
            if not line.strip():
                continue
            record = json.loads(line)
            asset = record["asset"]
            record["owner"] = OWNER_MAP.get(asset, "unknown")
            record["needs_review"] = record["owner"] == "unknown"
            dst.write(json.dumps(record, ensure_ascii=False) + "\n")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 14.11.5 Relatorio de mudancas

```python
#!/usr/bin/env python3
"""Generate a simple change report between two normalized snapshots."""

from __future__ import annotations

import json
from pathlib import Path


def load_assets(path: Path) -> set[str]:
    assets = set()
    if not path.exists():
        return assets
    for line in path.read_text(encoding="utf-8").splitlines():
        if not line.strip():
            continue
        assets.add(json.loads(line)["asset"])
    return assets


def main() -> int:
    old_assets = load_assets(Path("data/normalized/yesterday.jsonl"))
    new_assets = load_assets(Path("data/normalized/today.jsonl"))
    report = {
        "added": sorted(new_assets - old_assets),
        "removed": sorted(old_assets - new_assets),
        "total_new": len(new_assets),
    }
    Path("data/reports/change-report.json").write_text(
        json.dumps(report, indent=2, ensure_ascii=False) + "\n",
        encoding="utf-8",
    )
    print(json.dumps(report, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 14.11.6 Resultado esperado

```json
{
  "added": ["api.example.com"],
  "removed": [],
  "total_new": 3
}
```

### 14.11.7 Revisao humana

O pipeline detecta mudanca. O analista decide:

- o ativo e esperado?
- o owner esta correto?
- existe exposicao indevida?
- precisa ticket para o time responsavel?

Automacao entrega sinal; humano valida impacto.

---

## 14.12 Observabilidade avancada e reproducibilidade

### 14.12.1 Versionamento

Versione tudo que afeta resultado:

- codigo;
- schema;
- regras de normalizacao;
- allowlists;
- consultas;
- configuracao.

Exemplo:

```text
pipeline_version: 1.4.0
schema_version: 2026-12-01
scope_version: 2026-12-18
```

### 14.12.2 Manifesto de execucao

```json
{
  "run_id": "run-20261218-120000",
  "case_id": "OSINT-PIPE-001",
  "pipeline_version": "1.4.0",
  "schema_version": "2026-12-01",
  "input_files": ["data/raw/assets.jsonl"],
  "output_files": ["data/normalized/assets.jsonl"],
  "started_at": "2026-12-18T12:00:00Z",
  "finished_at": "2026-12-18T12:00:08Z",
  "status": "ok"
}
```

### 14.12.3 Reproducibilidade em 5 passos

1. salvar entrada bruta;
2. salvar configuracao;
3. salvar versao do codigo;
4. salvar manifesto;
5. salvar saida e rejeicoes.

### 14.12.4 Testes de pipeline

Mesmo sem infraestrutura pesada, voce pode testar com fixtures.

```text
tests/
  fixtures/
    assets_valid.jsonl
    assets_invalid.jsonl
  expected/
    assets.normalized.jsonl
```

Casos de teste:

- dominio valido normaliza;
- dominio invalido vai para rejeicao;
- campo fora de escopo bloqueia;
- registro duplicado nao repete;
- timestamp invalido falha.

### 14.12.5 Tabela de maturidade

| Nivel | Caracteristica |
|---|---|
| Inicial | script manual, sem logs |
| Basico | logs e pasta organizada |
| Repetivel | config versionada e dedupe |
| Gerenciado | metricas, alertas, runbook |
| Auditavel | manifesto, trilha completa, revisao |

---

## 14.13 Erros comuns e como evitar

### 14.13.1 Erros tecnicos

| Erro | Consequencia | Correcao |
|---|---|---|
| Sem timeout | job trava | definir timeout |
| Sem retry limit | loop infinito | max retries |
| Sem dedupe | dados inflados | chave/hash |
| Sem validacao | lixo no relatorio | schema/allowlist |
| Sem logs | debug impossivel | logs estruturados |
| Sem separacao raw/normalized | perde evidencia | camadas de dados |

### 14.13.2 Erros operacionais

| Erro | Consequencia | Correcao |
|---|---|---|
| Rodar fora do escopo | risco legal | scope check |
| Usar conta pessoal | contaminacao | identidade de servico |
| Token no codigo | vazamento | secret manager |
| Saida em pasta publica | exposicao | ACL e criptografia |
| Sem owner | abandono | definir responsavel |

### 14.13.3 Erros analiticos

- confundir indicador com conclusao;
- deixar pipeline "decidir" sem contexto;
- ignorar rejeicoes;
- nao revisar mudancas bruscas;
- usar dados antigos como atuais.

### 14.13.4 Anti-padroes

```text
Anti-padrao: "script unico faz tudo"
Problema: dificil testar, depurar e reexecutar.

Anti-padrao: "salva so o resultado final"
Problema: perde rastreabilidade.

Anti-padrao: "coleta tudo para decidir depois"
Problema: viola minimizacao.

Anti-padrao: "retry infinito porque a fonte e importante"
Problema: abuso e instabilidade.
```

---

## 14.14 Checklist operacional

### 14.14.1 Antes de rodar

```text
[ ] Escopo autorizado documentado?
[ ] Fontes permitidas confirmadas?
[ ] Segredos carregados de forma segura?
[ ] Ambiente correto (dev/test/prod)?
[ ] Diretorios de saida existem?
[ ] Limites de taxa configurados?
[ ] Runbook disponivel?
```

### 14.14.2 Durante a execucao

```text
[ ] Logs estao sendo gravados?
[ ] Erros estao sendo classificados?
[ ] Rejeicoes estao sendo salvas?
[ ] Taxa de retries esta normal?
[ ] Nenhum ativo fora de escopo apareceu?
```

### 14.14.3 Depois da execucao

```text
[ ] Manifesto foi gerado?
[ ] Contagens batem (lidos = aceitos + rejeitados)?
[ ] Saida foi validada?
[ ] Mudancas relevantes foram revisadas?
[ ] Dados sensiveis foram protegidos?
[ ] Retencao/limpeza foi aplicada?
```

### 14.14.4 Revisao de PR de pipeline

```text
[ ] O codigo tem timeout e limite de retry?
[ ] O parser tem testes com fixture invalida?
[ ] O output e deterministico?
[ ] O log nao expoe segredos?
[ ] O script falha de forma segura?
[ ] Existe documentacao de execucao?
```

---

## 14.15 Exercicios praticos

### Exercicio 1 — Desenho de pipeline

Desenhe um pipeline para monitorar mudancas em dominios autorizados. Inclua:

- entrada;
- coleta;
- normalizacao;
- dedupe;
- relatorio;
- log.

### Exercicio 2 — Normalizacao

Dado o registro abaixo, escreva a saida normalizada:

```json
{"asset":"WWW.Example.COM.","source":"DNS_SNAPSHOT","collected_at":"2026-12-18T10:00:00-03:00","tags":["Web","Brand"]}
```

### Exercicio 3 — Idempotencia

Explique como evitar duplicacao quando o mesmo job roda duas vezes no mesmo dia.

### Exercicio 4 — Rate limit

Um endpoint publico permite uso moderado. Proponha:

- timeout;
- intervalo entre requests;
- max retries;
- backoff;
- condicao de circuit breaker.

### Exercicio 5 — Logging seguro

Reescreva o log inseguro:

```text
INFO token=abcd1234 collected email=john.doe@example.com password=secret
```

### Exercicio 6 — Runbook

Crie um runbook de 15 linhas para um pipeline que normaliza CSV de ativos autorizados.

### Exercicio 7 — Politica de falha

Defina o que o pipeline deve fazer quando:

- 2% dos registros estao invalidos;
- 100% dos registros estao invalidos;
- aparece um ativo fora do escopo.

---

## 14.16 Resumo do capitulo

- Automacao em OSINT deve aumentar confiabilidade, nao volume cego.
- Pipelines bons separam coleta, normalizacao, validacao, enriquecimento e relatorio.
- Rate limiting, timeout e retries controlados protegem fontes e estabilidade.
- Idempotencia permite reprocessar sem duplicar.
- Logs estruturados e manifestos tornam o processo auditavel.
- Validacao de escopo e minimizacao sao controles de seguranca e compliance.
- Revisao humana continua necessaria para decisoes sensiveis.

---

## 14.17 Referencias e leituras recomendadas

- Google SRE Book, capitulos sobre monitoring, alerting e toil.
- OpenTelemetry Documentation, conceitos de logs, metricas e traces.
- The Twelve-Factor App, configuracao por ambiente e boas praticas operacionais.
- NIST SP 800-53, controles de auditoria, logging e controle de acesso.
- NIST SP 800-61, tratamento de incidentes e registro de evidencias.
- OWASP Logging Cheat Sheet, o que registrar e o que evitar.
- RFC 3339, formato de timestamps.

Ao aplicar automacao a OSINT, combine boas praticas de engenharia com politica interna, termos das fontes e requisitos legais.

---

## 14.18 Glossario rapido

| Termo | Definicao |
|---|---|
| Pipeline | Sequencia de etapas que transforma entrada em saida util |
| Idempotencia | Capacidade de repetir execucao sem efeito colateral duplicado |
| Backoff | Aumento progressivo do intervalo entre tentativas |
| Circuit breaker | Mecanismo que interrompe tentativas apos falhas repetidas |
| Quarentena | Area para registros invalidos ou suspeitos |
| Manifesto | Registro da execucao com versao, entradas e saidas |
| JSONL | Formato com um objeto JSON por linha |
| Runbook | Guia operacional para executar e diagnosticar um processo |
| Dedupe | Remocao de duplicatas |
| Observabilidade | Capacidade de entender o estado interno por logs, metricas e traces |
