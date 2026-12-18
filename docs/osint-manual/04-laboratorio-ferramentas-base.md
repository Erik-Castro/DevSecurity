---
layout: default
title: "04-laboratorio-ferramentas-base"
---

# Capitulo 4 — Laboratorio e Ferramentas Base

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Projetar um laboratorio de OSINT isolado, reproduzivel e seguro.
- Escolher entre maquina virtual, container e ambiente dedicado conforme o risco.
- Configurar navegadores e perfis separados para investigacoes autorizadas.
- Organizar estrutura de casos, evidencias, notas e exportacoes.
- Registrar coleta com logs, timestamps e hashes de integridade.
- Montar um inventario minimo de ferramentas base para OSINT defensivo.
- Instalar e validar ferramentas essenciais: Python, jq, curl, whois, dig e exiftool.
- Aplicar controles de OPSEC basicos no ambiente do investigador.
- Evitar erros comuns que contaminam evidencias ou expõem dados pessoais.
- Executar um fluxo de coleta seguro com documentacao rastreavel.

---

## 4.1 Por que um laboratorio dedicado importa

OSINT trabalha com fontes abertas, mas "aberto" nao significa "inofensivo". Durante uma investigacao legitima voce pode:

- acessar paginas maliciosas publicadas por terceiros;
- baixar documentos com macros, scripts ou metadados sensiveis;
- executar comandos que geram logs e artefatos locais;
- coletar dados pessoais que precisam de protecao;
- misturar identidade pessoal com atividade profissional.

Um laboratorio dedicado reduz esses riscos. Ele cria uma fronteira entre o ambiente pessoal e o ambiente de investigacao.

### 4.1.1 Riscos de trabalhar no sistema pessoal

| Risco | Exemplo | Consequencia |
|---|---|---|
| Contaminacao de identidade | Usar navegador pessoal logado em redes sociais | Associacao acidental entre analista e investigacao |
| Vazamento de dados | Salvar evidencias na pasta Downloads | Exposicao de PII em backup pessoal |
| Malware | Abrir documento suspeito no host | Comprometimento da estacao de trabalho |
| Perda de rastreabilidade | Rodar comandos soltos no terminal | Impossibilidade de reproduzir achados |
| Mistura de casos | Reutilizar mesma pasta para varios clientes | Vazamento cruzado de informacoes |
| Falha legal | Nao registrar data/hora e fonte | Evidencia fraca em auditoria ou processo |

### 4.1.2 O que um bom laboratorio entrega

Um laboratorio de OSINT bem montado entrega quatro propriedades:

1. **Isolamento**: o que acontece no lab nao contamina o host.
2. **Reprodutibilidade**: outra pessoa consegue repetir os passos.
3. **Rastreabilidade**: cada achado aponta para fonte, metodo e horario.
4. **Seguranca**: artefatos e dados coletados ficam protegidos.

```text
+---------------------+      +-------------------------+      +----------------------+
| Ambiente pessoal    |      | Laboratorio OSINT       |      | Storage de evidencias|
| - email pessoal     |  X   | - navegador dedicado    | ---> | - criptografado      |
| - redes sociais     |      | - ferramentas           |      | - acesso restrito    |
| - arquivos pessoais |      | - logs e snapshots      |      | - hashes             |
+---------------------+      +-------------------------+      +----------------------+
         |                               |
         +----------- sem mistura -------+
```

### 4.1.3 Quando um laboratorio e obrigatorio

Considere laboratorio obrigatorio quando:

- o caso envolve dados pessoais ou sensiveis;
- ha necessidade de cadeia de custodia;
- a coleta inclui arquivos de origem desconhecida;
- o trabalho e feito para cliente, empresa ou orgao publico;
- existe risco de retaliacao, assedio ou exposicao do analista;
- a investigacao pode ser questionada juridicamente.

Mesmo em pesquisas simples, o laboratorio e uma boa pratica. O custo de montar e menor que o custo de corrigir um incidente.

---

## 4.2 Principios de isolamento e seguranca

Antes de escolher ferramentas, defina principios. Ferramentas mudam; principios permanecem.

### 4.2.1 Principio do minimo privilegio

Use a menor permissao necessaria para cada tarefa.

Exemplos:

- nao usar conta de administrador para navegar;
- nao montar pastas pessoais dentro da VM sem necessidade;
- nao dar acesso de escrita ao storage de evidencias para quem so precisa ler;
- nao usar a mesma API key para todos os casos.

### 4.2.2 Principio da separacao

Separe por funcao e por caso.

| O que separar | Por que | Exemplo |
|---|---|---|
| Identidades | Evitar contaminacao | Perfil de navegador por caso |
| Casos | Evitar vazamento cruzado | Pasta `CASE-2026-001` isolada |
| Ferramentas | Reduzir superficie | VM de coleta separada da VM de analise |
| Credenciais | Limitar impacto | Chaves diferentes por projeto |
| Redes | Controlar exposicao | VPN corporativa aprovada quando aplicavel |

### 4.2.3 Principio da descartabilidade

O ambiente de coleta deve poder ser descartado sem dor. Se uma VM for contaminada por arquivo malicioso, voce restaura um snapshot limpo.

```text
Snapshot limpo -> coleta -> exporta evidencias -> descarta/volta snapshot
```

Isso so funciona se as evidencias estiverem fora da VM descartavel ou em storage controlado.

### 4.2.4 Principio da observabilidade

Tudo que importa deve deixar rastro:

- comandos executados;
- URLs acessadas;
- horarios;
- hashes;
- versoes de ferramentas;
- decisoes do analista.

Sem observabilidade, nao ha reproducao nem defesa tecnica.

### 4.2.5 Principio da minimizacao

Coletar apenas o necessario para responder aos PIRs. O laboratorio nao e desculpa para acumular dados.

Perguntas de controle:

```text
[ ] Este dado responde a um PIR?
[ ] Preciso armazenar o arquivo inteiro ou apenas o hash/metadado?
[ ] Posso mascarar dados pessoais no relatorio?
[ ] Qual e o prazo de retencao?
[ ] Quem tera acesso?
```

---

## 4.3 Modelos de laboratorio

Nao existe um unico modelo correto. A escolha depende do tipo de caso, do risco e da maturidade da equipe.

### 4.3.1 Opcao A: VM unica

Uma maquina virtual com navegador e ferramentas basicas.

**Vantagens:**
- simples de montar;
- facil de snapshotar;
- bom isolamento para iniciantes.

**Desvantagens:**
- mistura coleta e analise no mesmo lugar;
- exige disciplina de organizacao.

**Uso recomendado:** estudos, casos de baixo risco, treinamento.

### 4.3.2 Opcao B: duas VMs (coleta e analise)

Uma VM para navegar/coletar, outra para processar/analisar.

**Vantagens:**
- reduz risco de abrir artefato na mesma VM de navegacao;
- melhora separacao de funcoes;
- facilita descarte da VM de coleta.

**Desvantagens:**
- consome mais recursos;
- exige mecanismo seguro de transferencia.

**Uso recomendado:** casos corporativos, documentos suspeitos, rotina de SOC.

### 4.3.3 Opcao C: ambiente corporativo gerenciado

VMs ou VDI gerenciados por TI, com storage central, controle de acesso e logging.

**Vantagens:**
- governanca;
- backup e auditoria;
- alinhamento com compliance.

**Desvantagens:**
- menos flexibilidade;
- dependencia de processos internos.

**Uso recomendado:** empresas, consultorias, times com requisitos legais.

### 4.3.4 Opcao D: host dedicado fisico

Maquina fisica separada, usada apenas para investigacao.

**Vantagens:**
- isolamento forte do ambiente pessoal;
- bom desempenho.

**Desvantagens:**
- custo;
- menos pratico para snapshots rapidos;
- pode ser dificil de padronizar.

### 4.3.5 Comparacao rapida

| Modelo | Isolamento | Custo | Facilidade | Auditoria | Melhor para |
|---|---|---|---|---|---|
| VM unica | Medio | Baixo | Alta | Media | Iniciantes |
| 2 VMs | Alto | Medio | Media | Alta | Casos reais |
| Corporativo gerenciado | Alto | Medio/Alto | Media | Muito alta | Equipes |
| Host dedicado | Alto | Alto | Media | Media | Uso intensivo |

### 4.3.6 Recomendacao pratica

Para a maioria dos leitores deste manual:

```text
Comece com 1 VM Linux + storage criptografado + estrutura de caso.
Quando o volume crescer, evolua para 2 VMs (coleta/analise).
```

---

## 4.4 Escolha do hypervisor e do sistema

### 4.4.1 Hypervisors comuns

| Hypervisor | Pontos fortes | Pontos de atencao |
|---|---|---|
| VirtualBox | Gratuito, simples, multiplataforma | Performance moderada |
| KVM/libvirt | Forte em Linux, bom desempenho | Curva de aprendizado |
| VMware Workstation/Player | Maduro, boa usabilidade | Licenciamento/versoes |
| Hyper-V | Integrado ao Windows | Configuracao de rede varia |

O manual nao exige um hypervisor especifico. O importante e suportar:

- snapshots;
- rede configuravel;
- pastas compartilhadas controladas (ou desabilitadas);
- export/import de appliances.

### 4.4.2 Sistema operacional da VM

Uma distribuicao Linux e conveniente porque oferece:

- pacotes nativos para whois, dig, curl, jq, exiftool;
- Python facilmente disponivel;
- shell para automacao e logging;
- ferramentas de hash e compressao.

Distribuicoes comuns: Debian, Ubuntu, Fedora. Escolha uma que voce saiba manter atualizada.

### 4.4.3 Configuracao base da VM

Recomendacoes:

- disco criptografado no host ou na VM;
- 2 a 4 vCPU;
- 4 a 8 GB RAM (mais se usar navegador pesado);
- 40+ GB de disco;
- guest additions/tools apenas se necessario;
- clipboard compartilhado desabilitado por padrao;
- drag-and-drop desabilitado por padrao;
- pastas compartilhadas desabilitadas por padrao.

```text
Configuracao segura por padrao:
- Shared clipboard: disabled
- Drag and drop: disabled
- Shared folders: disabled
- USB passthrough: disabled unless needed
- Network: NAT or controlled mode
```

### 4.4.4 Snapshots

Snapshots sao pontos de retorno. Use antes de mudancas relevantes.

Boas praticas:

- criar snapshot "clean-base" apos instalar ferramentas;
- criar snapshot "pre-case" antes de caso arriscado;
- nomear snapshots com data e motivo;
- nao usar snapshot como backup permanente de evidencias.

Exemplo de nomenclatura:

```text
clean-base-2026-12-01
tools-updated-2026-12-15
pre-case-CASE-2026-001
```

### 4.4.5 Atualizacoes

Mantenha o sistema e ferramentas atualizados, mas com controle.

```bash
# Example: controlled update on Debian/Ubuntu
sudo apt update
sudo apt upgrade -y
python3 --version
curl --version | head -n 1
jq --version
dig -v
exiftool -ver
```

Registre a data da atualizacao e as versoes. Uma coleta feita com versao antiga de ferramenta pode ter comportamento diferente.

---

## 4.5 Arquitetura de rede e OPSEC do ambiente

O laboratorio precisa de conectividade, mas a rede deve ser tratada como parte do escopo.

### 4.5.1 Modos de rede

| Modo | Comportamento | Uso |
|---|---|---|
| NAT | VM sai pela rede do host com traducao | Padrao para coleta web |
| Bridged | VM aparece como host na rede local | Evitar em redes nao confiaveis |
| Host-only | VM fala apenas com host | Analise offline |
| Internal/isolated | Rede isolada entre VMs | Transferencia controlada |

Para iniciantes, NAT costuma ser suficiente. Evite bridged em redes que nao controla.

### 4.5.2 DNS no laboratorio

DNS e uma fonte de evidencia e tambem um vetor de vazamento de metadados.

Cuidados:

- saber qual resolvedor esta sendo usado;
- registrar consultas importantes;
- nao assumir que todo resolvedor retorna a mesma visao;
- em casos sensiveis, usar resolvedor definido pela politica do caso.

Exemplo de verificacao:

```bash
# Example: check resolver and basic DNS behavior
cat /etc/resolv.conf
dig +short example.com
dig @1.1.1.1 +short example.com
```

Se os resultados diferirem, registre ambos os contextos. Diferenca de DNS nao e automaticamente erro; pode ser CDN, geo, cache ou politica.

### 4.5.3 VPN, Tor e atribuicao

Ferramentas de rede nao sao "botao magico de anonimato" e nao devem ser usadas para violar regras.

Use apenas quando houver justificativa legitima e autorizada. Em muitos casos corporativos, o correto e usar rede aprovada e documentada, nao esconder origem.

Riscos de uso indevido:

- violar politica interna;
- criar falsa sensacao de seguranca;
- quebrar cadeia de custodia;
- introduzir endpoints nao confiaveis.

Para este manual, o padrao e: **rede documentada, conta separada, coleta proporcional**.

### 4.5.4 Controles de navegador e rede

```text
[ ] Navegador sem contas pessoais
[ ] Cookies/localStorage separados por caso
[ ] Downloads redirecionados para pasta do caso
[ ] DNS/resolvedor conhecido
[ ] Horario do sistema em UTC ou com timezone registrado
[ ] VPN/proxy usado somente se autorizado e documentado
```

### 4.5.5 Superficie de ataque do proprio laboratorio

Seu laboratorio tambem e alvo potencial.

Controles:

- nao instalar extensoes desnecessarias;
- nao logar em contas pessoais;
- nao abrir anexos fora da VM;
- manter sistema atualizado;
- desabilitar compartilhamentos automaticos;
- usar senhas fortes e disco criptografado.

---

## 4.6 Estrutura de diretorios e convencoes

Uma estrutura previsivel economiza tempo e evita perda de evidencias.

### 4.6.1 Estrutura base

```bash
# Example: create base workspace
mkdir -p "$HOME/osint-lab"/{cases,tools,templates,wordlists,exports,tmp}
mkdir -p "$HOME/osint-lab/tools"/{bin,scripts,logs}
chmod 700 "$HOME/osint-lab/cases" "$HOME/osint-lab/exports"
```

Estrutura sugerida:

```text
osint-lab/
├── cases/
├── tools/
│   ├── bin/
│   ├── scripts/
│   └── logs/
├── templates/
├── wordlists/
├── exports/
└── tmp/
```

### 4.6.2 Estrutura por caso

```bash
# Example: create case folders
CASE_ID="CASE-2026-001"
CASE_DIR="$HOME/osint-lab/cases/$CASE_ID"
mkdir -p "$CASE_DIR"/{notes,logs,evidence,screenshots,exports,reports,tmp}
mkdir -p "$CASE_DIR/evidence"/{raw,processed}
```

```text
CASE-2026-001/
├── notes/
│   ├── objective.md
│   ├── scope.md
│   ├── timeline.md
│   └── findings.md
├── logs/
│   ├── collection.log
│   ├── tool-versions.txt
│   └── hashes.sha256
├── evidence/
│   ├── raw/
│   └── processed/
├── screenshots/
├── exports/
├── reports/
└── tmp/
```

### 4.6.3 Convencao de nomes

Nomes de arquivo devem ser legiveis e ordenaveis.

Padrao sugerido:

```text
YYYYMMDDTHHMMSSZ_source_topic.ext
```

Exemplos:

```text
20261218T100500Z_dns_example-org_A.txt
20261218T100700Z_http_example-org_headers.txt
20261218T101000Z_whois_example-org.txt
20261218T101500Z_ct_example-org.json
```

Para evidencias numeradas:

```text
EV-2026-001-001-dns-a.txt
EV-2026-001-002-http-headers.txt
```

### 4.6.4 Modelo de nota de caso

```markdown
# Case Notes

- Case ID: CASE-2026-001
- Objective: Assess public technical exposure of example.org
- Authorization: Ticket SEC-2026-100
- Scope: example.org, www.example.org
- Out of scope: credentials, private systems, third-party customers
- Analyst: analyst-name
- Start: 2026-12-18T10:00:00Z
- End:
- Timezone: UTC
- Storage: encrypted workspace
- Retention: 30 days
```

### 4.6.5 Modelo de timeline

```markdown
# Timeline

| Time (UTC) | Action | Source | Output | Evidence ID |
|---|---|---|---|---|
| 2026-12-18T10:05:00Z | DNS A query | public DNS | 203.0.113.10 | EV-2026-001-001 |
| 2026-12-18T10:07:00Z | HTTP headers | https://example.org | 200 OK | EV-2026-001-002 |
```

### 4.6.6 O que nao guardar

Nao guarde por padrao:

- dumps completos sem relacao com o PIR;
- dados pessoais de terceiros fora do escopo;
- credenciais encontradas (registre existencia e acione processo seguro);
- capturas com informacoes irrelevantes de sua sessao pessoal.

Quando encontrar segredo exposto, o objetivo defensivo e reportar e mitigar, nao reutilizar.

---

## 4.7 Navegadores e perfis de investigacao

O navegador e uma das principais ferramentas de OSINT. Tambem e uma das principais fontes de contaminacao.

### 4.7.1 Por que nao usar o navegador pessoal

O navegador pessoal contem:

- sessoes autenticadas;
- historico;
- extensoes;
- cookies;
- auto-preenchimento;
- sincronizacao com contas pessoais.

Usar esse navegador em investigacao pode:

- revelar identidade do analista;
- misturar evidencias;
- acessar conteudo com privilegios pessoais sem perceber;
- vazar dados por extensoes.

### 4.7.2 Modelo de perfis separados

Crie perfis distintos por finalidade.

| Perfil | Uso | Configuracao |
|---|---|---|
| `osint-base` | Navegacao geral de coleta | Sem login pessoal, downloads no caso |
| `osint-case-001` | Caso especifico | Cookies isolados, notas do caso |
| `osint-admin` | Somente administracao de ferramentas locais | Sem uso para alvos |
| `personal` | Uso pessoal | Fora da VM de investigacao |

### 4.7.3 Configuracoes recomendadas

```text
[ ] Desabilitar sincronizacao de conta pessoal
[ ] Desabilitar preenchimento automatico de senhas/endereco
[ ] Definir mecanismo de busca padrao consciente
[ ] Revisar extensoes instaladas (minimo necessario)
[ ] Configurar pasta de download por caso
[ ] Ativar prompt de download
[ ] Bloquear notificacoes por padrao
[ ] Limpar dados ao encerrar quando apropriado
```

### 4.7.4 Extensoes: menos e mais

Extensoes podem ajudar, mas tambem capturam dados de navegacao.

Perguntas antes de instalar:

- quem desenvolve a extensao?
- quais permissoes pede?
- precisa ler todos os sites?
- envia dados para terceiros?
- e necessaria para o PIR?

Regra pratica:

```text
Se a extensao nao responde a uma necessidade clara do caso, nao instale.
```

### 4.7.5 Navegacao e captura

Ao visitar uma pagina relevante, registre:

- URL final (apos redirecionamentos);
- data/hora UTC;
- titulo;
- screenshot quando util;
- HTML ou PDF quando necessario;
- hash do artefato salvo.

Exemplo de registro manual:

```markdown
## Observation
- URL: https://example.org/about
- Final URL: https://www.example.org/about
- Collected at: 2026-12-18T10:15:00Z
- Method: manual browser visit (osint-base profile)
- Evidence: EV-2026-001-003-screenshot.png
- Notes: Public page lists official contact channels.
```

### 4.7.6 Cuidados com login

Coletar conteudo que exige login pessoal do analista mistura contexto e pode violar termos/politica.

Para este manual:

- prefira conteudo publico sem autenticacao;
- nao use conta pessoal para "ver melhor" um alvo;
- se uma conta for necessaria para um fluxo autorizado, use conta institucional aprovada e documentada;
- nunca use conta de terceiro.

### 4.7.7 Downloads seguros

Antes de baixar:

```text
[ ] O download e necessario?
[ ] Posso registrar apenas metadados?
[ ] O arquivo sera salvo na pasta do caso?
[ ] Vou calcular hash apos download?
[ ] Vou evitar abrir em aplicativo que execute macros?
```

Exemplo seguro:

```bash
# Example: download a public file into case evidence and hash it
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
curl -sSLo "$CASE_DIR/evidence/raw/public-notice.pdf" "https://example.org/public-notice.pdf"
sha256sum "$CASE_DIR/evidence/raw/public-notice.pdf" | tee -a "$CASE_DIR/logs/hashes.sha256"
```

Exemplo inseguro:

```bash
# Unsafe example: download to generic folder and open immediately
curl -sSLo /tmp/file.pdf "https://example.org/public-notice.pdf"
xdg-open /tmp/file.pdf
```

O exemplo inseguro perde contexto de caso e abre arquivo sem triagem.

---

## 4.8 Logging, timestamps e hashes

Rastreabilidade e o que transforma uma captura solta em evidencia util.

### 4.8.1 O que registrar

Minimo por acao relevante:

- quem executou;
- quando executou (UTC);
- de onde executou (VM/perfil);
- qual comando ou metodo;
- qual alvo/consulta;
- qual foi o resultado resumido;
- onde foi salvo;
- qual o hash.

### 4.8.2 Padrao de log

Um log simples em texto e melhor que nenhum log.

```bash
# Example: append a structured log entry
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
LOG_FILE="$CASE_DIR/logs/collection.log"
{
  echo "timestamp_utc=$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "analyst=analyst-name"
  echo "method=cli"
  echo "command=dig +short A example.org"
  echo "output_file=$CASE_DIR/evidence/raw/20261218T100500Z_dns_example-org_A.txt"
  echo "---"
} >> "$LOG_FILE"
```

### 4.8.3 Captura com tee

`tee` permite ver a saida e salvar ao mesmo tempo.

```bash
# Example: save command output while preserving terminal visibility
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
date -u +%Y-%m-%dT%H:%M:%SZ | tee "$CASE_DIR/evidence/raw/20261218T100500Z_time_utc.txt"
dig +short A example.org | tee "$CASE_DIR/evidence/raw/20261218T100500Z_dns_example-org_A.txt"
```

Para registrar tambem erros:

```bash
# Example: capture stdout and stderr
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
curl -sSI https://example.org > "$CASE_DIR/evidence/raw/20261218T100700Z_http_headers.txt" 2> "$CASE_DIR/logs/curl-errors.log"
```

### 4.8.4 Hashes de integridade

Hash ajuda a detectar alteracao acidental depois da coleta.

Algoritmos comuns:

| Algoritmo | Uso | Observacao |
|---|---|---|
| SHA-256 | Padrao recomendado | Bom equilibrio e amplo suporte |
| SHA-512 | Alternativa forte | Saida maior |
| MD5 | Legado | Nao usar como garantia forte |

```bash
# Example: hash all raw evidence files
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
cd "$CASE_DIR/evidence/raw"
sha256sum * > "$CASE_DIR/logs/hashes.sha256"
```

Verificacao posterior:

```bash
# Example: verify hashes later
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
cd "$CASE_DIR/evidence/raw"
sha256sum -c "$CASE_DIR/logs/hashes.sha256"
```

### 4.8.5 Quando gerar hash

Gere hash:

- imediatamente apos salvar artefato;
- antes de copiar para outro storage;
- antes de incluir no relatorio final;
- ao receber evidencia de outro analista.

### 4.8.6 Cadeia de custodia minima

Cadeia de custodia nao e burocracia inutil. Ela responde: "de onde veio este arquivo e quem mexeu nele?"

Modelo minimo:

```yaml
evidence_id: EV-2026-001-002
case_id: CASE-2026-001
file_name: 20261218T100700Z_http_headers.txt
source: https://example.org
collected_at_utc: 2026-12-18T10:07:00Z
collected_by: analyst-name
collection_method: curl -sSI https://example.org
sha256: "<hash>"
storage_path: cases/CASE-2026-001/evidence/raw/
access: restricted
notes: Public HTTP response headers only.
```

### 4.8.7 Registro de versoes de ferramentas

Versoes importam para reproducao.

```bash
# Example: record tool versions
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
{
  echo "timestamp_utc=$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  uname -a
  python3 --version
  jq --version
  curl --version | head -n 1
  whois --version 2>/dev/null || echo "whois version: unavailable"
  dig -v 2>&1 | head -n 1
  exiftool -ver | sed 's/^/exiftool /'
} > "$CASE_DIR/logs/tool-versions.txt"
```

Esse arquivo pequeno evita discussao futura sobre "mas na minha maquina funcionou".

---

## 4.9 Ferramentas base e inventario

Ferramentas sao meios, nao metodo. Ainda assim, um conjunto base bem conhecido reduz atrito.

### 4.9.1 Criterios para entrar no inventario

Uma ferramenta entra no inventario quando:

- resolve um tipo de PIR comum;
- tem fonte confiavel ou codigo auditavel;
- pode ser executada localmente ou com controle claro;
- permite exportar/logar resultados;
- nao exige violar termos ou controles.

### 4.9.2 Inventario minimo

| Ferramenta | Categoria | Uso defensivo | Saida tipica | Risco |
|---|---|---|---|---|
| python3 | Automacao | Normalizar dados, scripts de parsing | JSON/CSV/texto | Execucao de script nao revisado |
| jq | Parsing JSON | Filtrar respostas de APIs publicas | JSON | Mascarar erro com pipe |
| curl | HTTP client | Coletar headers e endpoints publicos | HTTP/texto | Requisicoes excessivas |
| whois | Registro | Consultar dados de registro | Texto | Interpretação sem contexto |
| dig | DNS | Consultar registros DNS | Texto | Confundir cache/visao |
| exiftool | Metadados | Inspecionar metadados de arquivos | Texto | Abrir arquivo em app insegura |
| sha256sum | Integridade | Hash de evidencias | Hash | Esquecer de registrar |
| git | Versionamento | Controlar notas/scripts | Historico | Commitar dados sensiveis |

### 4.9.3 Inventario opcional (avancado)

| Ferramenta | Quando usar | Observacao |
|---|---|---|
| rdap | Consulta de registro estruturada | Complementa whois |
| amass/subfinder | Enumeracao passiva de DNS | Usar apenas em escopo autorizado |
| theHarvester | Descoberta inicial | Validar resultados manualmente |
| SpiderFoot | Automacao | Revisar modulos e limites |
| Maltego | Visualizacao de relacoes | Controlar custos/licenca |
| Obsidian/Joplin | Notas | Nao armazenar segredos em claro |

### 4.9.4 Politica de instalacao

```text
[ ] Instalar apenas de repositorios oficiais ou fontes confiaveis
[ ] Verificar assinatura/checksum quando disponivel
[ ] Registrar versao instalada
[ ] Testar em caso de exemplo
[ ] Revisar scripts antes de executar
[ ] Evitar "one-liner" obscuro copiado da internet
```

### 4.9.5 Matriz de escolha por pergunta

| PIR / Pergunta | Ferramenta base | Evidencia esperada |
|---|---|---|
| Quais IPs resolvem o dominio? | dig | Saida DNS + timestamp |
| Quem e o registrante/contato tecnico? | whois/rdap | Registro textual/JSON |
| O servidor expoe headers de seguranca? | curl | Resposta HTTP |
| O documento publico tem metadados? | exiftool | Metadados extraidos |
| A API publica retorna quais campos? | curl + jq | JSON filtrado |
| O arquivo coletado foi alterado? | sha256sum | Hash registrado |

---

## 4.10 Setup seguro das ferramentas base

Esta secao mostra instalacao e validacao defensiva. Os comandos variam por distribuicao; adapte conforme seu ambiente.

### 4.10.1 Python

Python e util para normalizar dados, gerar relatorios e automatizar tarefas pequenas.

```bash
# Example: install Python on Debian/Ubuntu
sudo apt update
sudo apt install -y python3 python3-pip python3-venv

# Example: validate
python3 --version
python3 -m pip --version
```

Crie ambiente virtual por projeto/caso quando houver scripts:

```bash
# Example: isolated Python environment for case tooling
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
python3 -m venv "$CASE_DIR/tmp/.venv"
source "$CASE_DIR/tmp/.venv/bin/activate"
python -m pip install --upgrade pip
python -c "print('python-ok')"
deactivate
```

Por que ambiente virtual importa:

- evita conflito de dependencias;
- facilita registrar versoes;
- reduz impacto no sistema base.

### 4.10.2 jq

`jq` e excelente para filtrar JSON de forma reproduzivel.

```bash
# Example: install and validate jq
sudo apt install -y jq
jq --version
echo '{"domain":"example.org","status":"ok"}' | jq '.domain'
```

Exemplo defensivo com arquivo:

```bash
# Example: extract specific fields from JSON evidence
cat > /tmp/sample.json <<'JSON'
{
  "query": "example.org",
  "results": [
    {"name": "www.example.org", "type": "A"},
    {"name": "mail.example.org", "type": "MX"}
  ]
}
JSON

jq -r '.results[] | [.name, .type] | @tsv' /tmp/sample.json
```

### 4.10.3 curl

`curl` e util para coletar headers, arquivos publicos e respostas de APIs.

```bash
# Example: install and validate curl
sudo apt install -y curl
curl --version | head -n 1
```

Exemplos seguros:

```bash
# Example: fetch only HTTP headers from a public site
curl -sSI https://example.org | head -n 20

# Example: save response headers and body metadata separately
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
curl -sS -D "$CASE_DIR/evidence/raw/headers.txt" -o "$CASE_DIR/evidence/raw/body.html" https://example.org
wc -c "$CASE_DIR/evidence/raw/body.html"
```

Boas praticas com curl:

- use timeout;
- limite redirecionamentos quando necessario;
- registre URL final;
- evite loops e downloads massivos;
- respeite termos e politicas do servico.

```bash
# Example: controlled request with timeout and limited redirects
curl -sS --max-time 15 --max-redirs 3 -I https://example.org
```

### 4.10.4 whois

`whois` consulta informacoes de registro. Os campos variam por TLD e registrar.

```bash
# Example: install and validate whois
sudo apt install -y whois
whois --version 2>/dev/null || echo "whois installed"
```

Uso defensivo:

```bash
# Example: collect WHOIS for a domain you are authorized to assess
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
whois example.org | tee "$CASE_DIR/evidence/raw/20261218T101000Z_whois_example-org.txt"
```

Cuidados:

- dados podem estar redigidos por privacidade;
- WHOIS nao prova propriedade atual sem contexto;
- nao use dados para assedio ou contato abusivo.

### 4.10.5 dig

`dig` (dnsutils/bind-utils) consulta DNS.

```bash
# Example: install and validate dig
sudo apt install -y dnsutils
dig -v
```

Consultas basicas:

```bash
# Example: basic DNS records
dig +short A example.org
dig +short AAAA example.org
dig +short MX example.org
dig +short TXT example.org
dig +short NS example.org
```

Consulta com mais contexto:

```bash
# Example: full answer with timestamped evidence
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
{
  echo "timestamp_utc=$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  dig example.org A +noall +answer
} | tee "$CASE_DIR/evidence/raw/20261218T100500Z_dns_example-org_A.txt"
```

### 4.10.6 exiftool

`exiftool` inspeciona metadados de imagens e documentos.

```bash
# Example: install and validate exiftool
sudo apt install -y libimage-exiftool-perl
exiftool -ver
```

Uso seguro:

```bash
# Example: inspect metadata from a file already saved in evidence
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
exiftool "$CASE_DIR/evidence/raw/public-notice.pdf" | tee "$CASE_DIR/evidence/processed/public-notice.exif.txt"
```

Cuidados:

- metadados podem conter PII;
- nao publique metadados brutos sem revisao;
- tratar arquivos como potencialmente maliciosos.

### 4.10.7 Utilitarios de apoio

```bash
# Example: useful supporting tools
sudo apt install -y git ripgrep fd-find coreutils
```

| Utilitario | Uso |
|---|---|
| git | versionar notas e scripts (sem segredos) |
| ripgrep (`rg`) | buscar termos em evidencias textuais |
| sha256sum | hash de arquivos |
| find | localizar arquivos por data/nome |
| sed/awk | transformacoes simples |

---

## 4.11 Fluxo pratico: do zero ao primeiro caso

Este fluxo mostra como preparar um caso de forma segura.

### 4.11.1 Cenario autorizado

```text
Cenario: avaliacao defensiva autorizada do dominio example.org.
Objetivo: coletar sinais tecnicos publicos basicos (DNS, WHOIS, headers).
Restricoes: sem login, sem brute force, sem exploracao, sem coleta excessiva.
```

### 4.11.2 Passo a passo

```bash
# Example: complete safe baseline workflow
set -euo pipefail

CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"
mkdir -p "$BASE"/{notes,logs,evidence/raw,evidence/processed,screenshots,exports,reports,tmp}

cat > "$BASE/notes/objective.md" <<'EOF'
# Objective
Assess public technical exposure for example.org under authorized ticket SEC-2026-100.
EOF

cat > "$BASE/notes/scope.md" <<'EOF'
# Scope
In scope: example.org, www.example.org
Out of scope: credentials, authentication attempts, vulnerability exploitation, personal data collection
EOF

date -u +%Y-%m-%dT%H:%M:%SZ > "$BASE/notes/started_at_utc.txt"
```

### 4.11.3 Coleta tecnica minima

```bash
# Example: DNS, WHOIS and HTTP headers with evidence files
CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"
TS="$(date -u +%Y%m%dT%H%M%SZ)"

dig +short A example.org | tee "$BASE/evidence/raw/${TS}_dns_example-org_A.txt"
dig +short MX example.org | tee "$BASE/evidence/raw/${TS}_dns_example-org_MX.txt"
dig +short TXT example.org | tee "$BASE/evidence/raw/${TS}_dns_example-org_TXT.txt"
whois example.org > "$BASE/evidence/raw/${TS}_whois_example-org.txt"
curl -sSI --max-time 15 https://example.org > "$BASE/evidence/raw/${TS}_http_example-org_headers.txt"
```

### 4.11.4 Registro de log

```bash
# Example: append a simple collection event
CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"
printf '%s | %s | %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "collector=analyst-name" "action=baseline dns/whois/http headers collected for example.org" >> "$BASE/logs/collection.log"
```

### 4.11.5 Hash e verificacao

```bash
# Example: hash evidence
CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"
cd "$BASE/evidence/raw"
sha256sum * > "$BASE/logs/hashes.sha256"
sha256sum -c "$BASE/logs/hashes.sha256"
```

### 4.11.6 Resumo inicial

```bash
# Example: generate a quick technical summary
CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"
{
  echo "# Baseline Summary"
  echo
  echo "## A records"
  cat "$BASE"/evidence/raw/*_dns_example-org_A.txt 2>/dev/null || true
  echo
  echo "## MX records"
  cat "$BASE"/evidence/raw/*_dns_example-org_MX.txt 2>/dev/null || true
  echo
  echo "## HTTP headers (first lines)"
  head -n 10 "$BASE"/evidence/raw/*_http_example-org_headers.txt 2>/dev/null || true
} > "$BASE/reports/baseline-summary.md"
```

### 4.11.7 O que esse fluxo faz certo

- separa caso por pasta;
- define objetivo e escopo;
- salva saidas brutas;
- registra timestamp;
- calcula hashes;
- produz resumo sem alterar evidencias originais.

### 4.11.8 O que esse fluxo nao faz

- nao explora vulnerabilidades;
- nao tenta acessar areas restritas;
- nao coleta dados pessoais desnecessarios;
- nao faz varredura agressiva;
- nao conclui propriedade/atribucao sem corroboracao.

---

## 4.12 Gestao de evidencias e notas

Ferramentas coletam dados; notas explicam significado.

### 4.12.1 Separar bruto de processado

Mantenha duas camadas:

- `evidence/raw/`: saidas originais, sem edicao manual.
- `evidence/processed/`: extratos, normalizacoes, tabelas, resumos.

Nunca sobrescreva o arquivo bruto. Se precisar limpar dados, gere um derivado.

### 4.12.2 Template de evidencia JSON

```json
{
  "evidence_id": "EV-2026-001-001",
  "case_id": "CASE-2026-001",
  "collected_at_utc": "2026-12-18T10:05:00Z",
  "collector": "analyst-name",
  "source_type": "dns",
  "source": "public DNS resolution for example.org",
  "method": "dig +short A example.org",
  "file_path": "evidence/raw/20261218T100500Z_dns_example-org_A.txt",
  "sha256": "<hash>",
  "confidence": "high",
  "contains_pii": false,
  "notes": "A record observed at collection time."
}
```

### 4.12.3 Template de achado

```markdown
# Finding FIND-2026-001

- Case: CASE-2026-001
- Summary: Public A record resolves example.org to 203.0.113.10.
- Confidence: High
- Impact: Inventory visibility; confirms current public resolution.
- Evidence:
  - EV-2026-001-001
  - EV-2026-001-004
- Recommendation: Validate ownership in asset inventory.
- Legal/Privacy notes: No personal data collected.
```

### 4.12.4 Notas de incerteza

Toda analise deve separar fato de inferencia.

```text
Fato: o dominio resolveu para 203.0.113.10 no momento da coleta.
Inferencia: o IP pode pertencer a provedor de hospedagem compartilhada.
Nao concluir: que o IP identifica uma pessoa ou organizaçao especifica sem mais evidencias.
```

### 4.12.5 Controle de acesso

Mesmo em ambiente pequeno:

- criptografe disco ou pasta;
- use senha forte;
- limite quem recebe exportacoes;
- evite enviar evidencias por canais pessoais;
- remova arquivos temporarios ao final.

### 4.12.6 Retencao e descarte

Defina retencao no inicio:

```yaml
retention_policy:
  default_days: 30
  legal_hold: true_if_required
  delete_after_report: true
  secure_delete: true
  review_owner: security-manager
```

Descarte sem politica e receita para acumulo de dados desnecessarios.

---

## 4.13 Erros comuns e como evitar

### 4.13.1 Erros tecnicos

| Erro | Por que e ruim | Correcao |
|---|---|---|
| Rodar comandos sem salvar saida | Perde evidencia | Usar `tee` e logs |
| Misturar arquivos de casos | Contamina investigacao | Um diretorio por caso |
| Usar navegador pessoal | Vaza identidade/contexto | Perfil dedicado em VM |
| Nao gerar hash | Dificulta integridade | `sha256sum` apos coleta |
| Instalar ferramenta aleatoria | Risco de malware | Fonte oficial + revisao |
| Nao registrar versoes | Dificulta reproducao | Arquivo `tool-versions.txt` |

### 4.13.2 Erros de processo

| Erro | Impacto | Correcao |
|---|---|---|
| Coletar sem PIR | Sobrecoleta | Escrever objetivo/PIR |
| Guardar PII desnecessaria | Risco legal | Minimizacao e mascaramento |
| Concluir alem da evidencia | Falso positivo | Classificar confianca |
| Nao anotar horario | Linha do tempo quebrada | Timestamp UTC |
| Compartilhar pasta inteira | Excesso de exposicao | Exportar apenas necessario |

### 4.13.3 Exemplo seguro vs inseguro

#### Coleta de headers

Seguro:

```bash
# Safe: scoped, logged, saved to case
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-001"
curl -sSI --max-time 15 https://example.org | tee "$CASE_DIR/evidence/raw/http_headers.txt"
sha256sum "$CASE_DIR/evidence/raw/http_headers.txt" >> "$CASE_DIR/logs/hashes.sha256"
```

Inseguro:

```bash
# Unsafe: no scope, no evidence path, no hash, no log
curl https://example.org
```

#### Inspecao de documento

Seguro:

```bash
# Safe: inspect metadata after controlled download
exiftool "$CASE_DIR/evidence/raw/public-notice.pdf" > "$CASE_DIR/evidence/processed/public-notice.exif.txt"
```

Inseguro:

```bash
# Unsafe: execute/open unknown file on host
xdg-open ~/Downloads/public-notice.docm
```

### 4.13.4 Anti-padroes de automacao

Evite scripts que:

- fazem requisicoes sem limite;
- nao tratam erro;
- salvam credenciais em texto puro;
- coletam mais dados do que o necessario;
- nao registram origem e horario.

Exemplo de automacao ruim:

```python
# Unsafe example: no scope, no logging, no rate limit, no error handling
import requests

for name in open("names.txt"):
    r = requests.get("https://example.com/search?q=" + name)
    print(r.text)
```

Exemplo de automacao melhor (defensivo e controlado):

```python
# Safe example: explicit scope, timeout, logging, limited fields
import csv
import json
import sys
import time
from datetime import datetime, timezone
from urllib.request import urlopen, Request

# Example target list must be authorized and predefined.
targets = ["https://example.org/"]
log_path = "collection-log.ndjson"

with open(log_path, "a", encoding="utf-8") as log_file:
    for url in targets:
        started = datetime.now(timezone.utc).isoformat()
        record = {"started_at_utc": started, "url": url}
        try:
            req = Request(url, headers={"User-Agent": "osint-lab/1.0 (authorized-assessment)"})
            with urlopen(req, timeout=10) as response:
                record["status"] = response.status
                record["final_url"] = response.geturl()
                record["content_type"] = response.headers.get("Content-Type", "")
        except Exception as exc:
            record["error"] = str(exc)
        log_file.write(json.dumps(record, ensure_ascii=False) + "\n")
        time.sleep(1)
```

Este script ainda e simples, mas ja tem escopo explicito, timeout, log e pausa.

---

## 4.14 Caso hipotetico autorizado: avaliacao de exposicao documental

### 4.14.1 Contexto

Uma equipe de seguranca recebe um pedido autorizado para verificar se documentos publicos do dominio `example.org` expõem metadados sensiveis. O escopo foi aprovado por ticket interno e limita a coleta a arquivos publicamente listados na pagina de imprensa.

### 4.14.2 Escopo e limites

```yaml
case_id: CASE-2026-014
authorization: SEC-TICKET-441
objective: "Identify sensitive metadata in public documents"
in_scope:
  - "public press pages on example.org"
  - "public PDF files linked from those pages"
out_of_scope:
  - "authenticated areas"
  - "private cloud storage"
  - "credential testing"
  - "social engineering"
allowed_actions:
  - "download publicly linked files"
  - "extract metadata locally"
  - "record evidence and hashes"
prohibited_actions:
  - "bypass access controls"
  - "use leaked credentials"
  - "collect unrelated personal data"
```

### 4.14.3 Execucao segura

```bash
# Example: controlled collection of a publicly linked PDF
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-014"
mkdir -p "$CASE_DIR"/{notes,logs,evidence/raw,evidence/processed,reports}
cd "$CASE_DIR"

curl -sS --max-time 15 -o evidence/raw/press-release.pdf "https://example.org/press/press-release.pdf"
sha256sum evidence/raw/press-release.pdf | tee logs/hashes.sha256
exiftool evidence/raw/press-release.pdf > evidence/processed/press-release.exif.txt
```

### 4.14.4 Registro de evidencia

```yaml
evidence_id: EV-2026-014-001
case_id: CASE-2026-014
collected_at_utc: "2026-12-18T14:00:00Z"
source_url: "https://example.org/press/press-release.pdf"
method: "curl download of publicly linked document"
analyst: "analyst-name"
sha256: "<hash>"
notes: "Metadata reviewed locally; no execution of embedded content."
```

### 4.14.5 Resultado e decisao

Achado hipotetico:

```text
Fato observado: metadado Author mostra nome de usuario interno.
Confianca: alta para existencia do metadado; media para vinculo com pessoa atual.
Impacto: exposicao de padrao de nomeacao interna pode apoiar engenharia social.
Acao defensiva: sanitizar metadados antes da publicacao e revisar processo editorial.
```

O que nao fazer:

```text
- nao contatar a pessoa identificada;
- nao tentar adivinhar senha com base no nome;
- nao publicar o documento bruto com PII em canal aberto;
- nao extrapolar para alegacoes sem corroboracao.
```

---

## 4.15 Checklists operacionais

### 4.15.1 Checklist de preparacao do laboratorio

```text
[ ] VM ou ambiente dedicado criado
[ ] Disco/armazenamento criptografado
[ ] Sistema atualizado
[ ] Snapshot limpo criado
[ ] Navegador sem conta pessoal
[ ] Extensoes revisadas
[ ] Pasta base osint-lab criada
[ ] Modelo de notas disponivel
[ ] Ferramentas base instaladas e validadas
[ ] Relogio/timezone compreendidos (preferencia UTC nos logs)
```

### 4.15.2 Checklist antes de iniciar um caso

```text
[ ] Objetivo escrito
[ ] Autorizacao/base legal confirmada
[ ] Escopo e fora de escopo definidos
[ ] PIRs definidos
[ ] Estrutura de caso criada
[ ] Pasta de logs e evidencias pronta
[ ] Politica de retencao definida
[ ] Canais de reporte definidos
[ ] Riscos de privacidade avaliados
```

### 4.15.3 Checklist durante a coleta

```text
[ ] Cada acao relevante tem timestamp
[ ] Cada arquivo salvo tem origem registrada
[ ] Hash gerado para artefatos importantes
[ ] Nenhuma coleta fora do escopo
[ ] Nenhum dado pessoal desnecessario armazenado
[ ] Erros e limites registrados
[ ] Downloads salvos na pasta do caso
[ ] Ferramentas usadas com parametros seguros
```

### 4.15.4 Checklist de encerramento

```text
[ ] Evidencias brutas preservadas
[ ] Hashes verificados
[ ] Notas de incerteza registradas
[ ] Dados temporarios revisados
[ ] Relatorio separa fato, inferencia e recomendacao
[ ] Dados sensiveis mascarados quando necessario
[ ] Storage com acesso restrito
[ ] Retencao/descarte agendado
```

### 4.15.5 Checklist de qualidade da evidencia

| Item | Pergunta | Sim/Nao |
|---|---|---|
| Fonte | A origem esta clara? | |
| Tempo | Existe timestamp UTC? | |
| Metodo | O comando/processo foi registrado? | |
| Integridade | Existe hash? | |
| Contexto | O resultado tem contexto suficiente? | |
| Relevancia | O dado responde a um PIR? | |
| Privacidade | Houve minimizacao? | |
| Reproducao | Outra pessoa consegue repetir? | |

---

## 4.16 Exercicios praticos

### Exercicio 1 — Montar estrutura de caso

Crie localmente uma estrutura para `CASE-2026-TRAINING-001` com pastas de notas, logs, evidencias, reports e screenshots.

Criterio de sucesso:

- diretorios criados;
- arquivo `objective.md` com objetivo defensivo;
- arquivo `scope.md` com in-scope e out-of-scope.

### Exercicio 2 — Registrar versoes

Gere um arquivo `tool-versions.txt` com as versoes de Python, jq, curl, dig e exiftool.

Criterio de sucesso:

- arquivo contem timestamp UTC;
- todas as ferramentas base aparecem.

### Exercicio 3 — Coleta DNS controlada

Use `dig` para coletar registros A, MX e TXT de `example.org` (ou dominio de laboratorio autorizado). Salve cada saida em arquivo separado.

Criterio de sucesso:

- arquivos nomeados com timestamp;
- log registra os comandos;
- hashes gerados.

### Exercicio 4 — Headers HTTP com rastreabilidade

Colete headers HTTP de um site publico autorizado com `curl -sSI --max-time 15`.

Criterio de sucesso:

- saida salva em `evidence/raw`;
- comando e horario registrados;
- resumo no relatorio sem conclusoes exageradas.

### Exercicio 5 — Metadados de documento

Baixe um documento publico de exemplo e extraia metadados com `exiftool`.

Criterio de sucesso:

- hash do arquivo salvo;
- metadados em `evidence/processed`;
- nota sobre PII potencial.

### Exercicio 6 — Revisao de risco

Analise o script abaixo e liste 5 problemas:

```python
# Review exercise: identify issues
import requests
for d in open('domains.txt'):
    print(requests.get('http://' + d.strip() + '/login', verify=False).text)
```

Resposta esperada (resumo):

- sem escopo/autorizacao visivel;
- sem timeout;
- sem logging;
- sem tratamento de erro;
- HTTP inseguro e coleta potencialmente excessiva;
- nome de arquivo/saida sem estrutura de caso.

### Exercicio 7 — Decisao de minimizacao

Voce encontra em um PDF publico um email pessoal irrelevante ao PIR. O que registrar?

Resposta esperada:

- registrar existencia da exposicao de forma mascarada;
- nao copiar o dado pessoal para notas abertas;
- avaliar necessidade real de manter o arquivo;
- aplicar controle de acesso e retencao.

---

## 4.17 Referencias e leitura recomendada

- NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response (conceitos de integridade e manuseio de evidencias).
- NIST SP 800-53: controles de auditoria, acesso e protecao de midia (referencia para controles de laboratorio).
- FIRST TLP (Traffic Light Protocol): classificacao de compartilhamento de informacao.
- RFC 3227: Guidelines for Evidence Collection and Archiving (principios de coleta e preservacao).
- Documentacao oficial do `curl`: https://curl.se/docs/
- Documentacao oficial do `jq`: https://jqlang.org/manual/
- Documentacao oficial do ExifTool: https://exiftool.org/
- Documentacao ISC BIND/dig: https://bind9.readthedocs.io/
- OWASP Testing Guide (coleta passiva e limites de interacao): https://owasp.org/www-project-web-security-testing-guide/

### 4.17.1 Leituras do proprio repositorio

- `docs/osint-manual/01-fundamentos-osint.md`
- `docs/osint-manual/02-metodologia-planejamento.md`
- `docs/osint-manual/03-opsec-privacidade.md` (quando disponivel)
- `CONTRIBUTING.md`

### 4.17.2 Nota final

Um laboratorio de OSINT nao precisa ser complexo para ser profissional. Ele precisa ser controlado. Comece com o basico: isolamento, estrutura de caso, logs, hashes e ferramentas conhecidas. A partir disso, voce consegue crescer sem perder rastreabilidade, seguranca e etica.
