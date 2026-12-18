---
layout: default
title: "06-dominios-dns-infraestrutura"
---

# Capitulo 6 — Dominios, DNS e Infraestrutura

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Mapear a superficie publica de dominios e infraestrutura com abordagem defensiva.
- Consultar e interpretar registros WHOIS/RDAP com cautela.
- Entender os principais registros DNS (A, AAAA, MX, TXT, CNAME, NS, SOA) e seu valor investigativo.
- Usar `dig`, `curl` e `jq` para coleta segura e reproduzivel.
- Interpretar resultados de Certificate Transparency (CT logs) sem tirar conclusoes precipitadas.
- Relacionar ASN, IP e reverse DNS para contexto de infraestrutura.
- Compreender o conceito de passive DNS e suas limitacoes.
- Aplicar regras de atribuicao cautelosa para evitar falsos positivos.
- Registrar evidencias tecnicas com timestamp, hash e contexto.

---

## 6.1 Por que dominios e DNS sao centrais no OSINT

Dominios e DNS conectam nomes legiveis a infraestrutura tecnica. Para OSINT defensivo, isso ajuda a responder perguntas como:

- quais ativos publicos a organizacao controla?
- quais servicos estao expostos?
- quais provedores e configuracoes aparecem publicamente?
- ha sinais de typosquatting, subdominios esquecidos ou configuracao fraca?

O DNS e uma fonte poderosa porque e publico por natureza. Mas ele tambem e facil de interpretar errado.

### 6.1.1 O que DNS pode dizer

| Pergunta | Registro/fonte | Valor |
|---|---|---|
| Qual IP responde pelo nome? | A/AAAA | Mapeamento basico |
| Quem recebe email? | MX | Dependencia de provedor |
| Quais politicas de email existem? | TXT (SPF/DMARC) | Postura de autenticacao |
| Qual e o nameserver? | NS | Delegacao/fornecedor |
| Existe alias? | CNAME | Relacao entre nomes |
| Quais nomes apareceram em certificados? | CT logs | Descoberta passiva |

### 6.1.2 O que DNS nao diz sozinho

DNS nao prova:

- quem e o dono real por tras de um IP;
- que um host e vulneravel;
- que um subdominio pertence formalmente ao inventario autorizado sem validacao;
- que um servico e malicioso apenas por usar certo provedor.

```text
DNS mostra relacoes tecnicas observaveis.
Atribuicao exige corroboracao.
```

---

## 6.2 Modelo mental de infraestrutura publica

Antes de coletar, tenha um modelo simples.

```text
Dominio
  ├─ Registro (WHOIS/RDAP)
  ├─ DNS
  │   ├─ A/AAAA -> IP
  │   ├─ MX -> mail host
  │   ├─ TXT -> SPF/DMARC/verification
  │   ├─ NS -> delegation
  │   └─ CNAME -> alias
  ├─ Certificados (CT logs)
  └─ Servicos publicos observaveis
        ├─ HTTP headers
        ├─ banners (quando autorizados e seguros)
        └─ metadata tecnica
```

### 6.2.1 Entidades e observaveis

| Entidade | Observaveis | Relacao |
|---|---|---|
| Dominio | A, MX, NS, TXT | resolve/usa/delega |
| Hostname | IP, CNAME, cert | aponta para |
| IP | ASN, reverse DNS | roteado por / resolve para |
| Certificado | SANs, issuer, datas | cobre nomes |
| Organizacao | dominios, ASNs | possui/usa (com validacao) |

### 6.2.2 Escopo defensivo

Em um assessment autorizado, o escopo pode incluir:

- dominio principal e subdominios;
- registros DNS publicos;
- CT logs;
- infraestrutura de hosting/CDN observada;
- metadados tecnicos de respostas HTTP.

Fora de escopo (neste capitulo):

- varredura agressiva de portas;
- brute force de subdominios com alto volume;
- exploracao de servicos;
- acesso a paineis.

---

## 6.3 WHOIS e RDAP

WHOIS e RDAP sao mecanismos para consultar dados de registro de dominios e, em alguns casos, recursos IP/ASN.

### 6.3.1 WHOIS

WHOIS e um protocolo/servico tradicional de consulta de registro. A saida varia por TLD e registrador.

Informacoes que podem aparecer:

- registrar;
- datas de criacao/atualizacao/expiracao;
- nameservers;
- status do dominio;
- contatos (muitas vezes redigidos);
- abuse contact.

Exemplo seguro:

```bash
# Example: WHOIS lookup for a public domain
whois example.org | tee /tmp/whois-example-org.txt
```

### 6.3.2 RDAP

RDAP (Registration Data Access Protocol) e um sucessor mais estruturado, geralmente com resposta JSON.

Vantagens:

- formato estruturado;
- melhor para automacao;
- campos mais consistentes (dependendo da implementacao).

Exemplo de consulta RDAP com curl:

```bash
# Example: RDAP query using a public RDAP endpoint
curl -sS "https://rdap.org/domain/example.org" | jq '.ldhName, .status, .nameservers[].ldhName'
```

### 6.3.3 Limitacoes e privacidade

WHOIS/RDAP nao sao "verdade absoluta" sobre propriedade operacional.

Limitacoes:

- redacao por privacidade (GDPR e politicas de registrars);
- dados de reseller/registrar que confundem;
- contatos tecnicos terceirizados;
- uso de privacy/proxy services.

Riscos de interpretacao:

```text
Errado: "O contato WHOIS e o atacante."
Certo: "O registro lista este contato/abuse email; dado pode estar redigido ou terceirizado."
```

### 6.3.4 O que registrar

```yaml
evidence_type: whois
query: example.org
collected_at_utc: "2026-12-18T12:00:00Z"
tool: whois
source: "TLD WHOIS service"
notes: "Fields may be redacted by registrar/privacy policy"
```

### 6.3.5 Uso defensivo de WHOIS/RDAP

Casos legitimos:

- inventario de dominios proprios;
- verificar datas de expiracao;
- identificar registrar para processo de takedown autorizado;
- localizar canal de abuso;
- validar consistencia de nameservers.

Casos indevidos:

- coletar dados pessoais para assedio;
- publicar dados de contato redigidos/privados sem necessidade;
- usar informacao para engenharia social.

---

## 6.4 DNS: fundamentos rapidos

DNS (Domain Name System) traduz nomes em dados que sistemas usam para conectar servicos.

### 6.4.1 Fluxo de resolucao

```text
Cliente/Resolver -> Recursive Resolver -> Root -> TLD -> Authoritative Nameserver -> Resposta
```

Simplificado:

1. Voce pergunta `www.example.org`.
2. O resolvedor recursivo busca a resposta (ou usa cache).
3. A resposta volta com registros e TTL.

### 6.4.2 Conceitos importantes

| Conceito | Significado | Por que importa |
|---|---|---|
| Authoritative nameserver | Servidor que responde oficialmente pela zona | Fonte primaria de DNS |
| Recursive resolver | Resolve em nome do cliente | Pode ter cache/visao diferente |
| Zone | Conjunto de registros de um dominio | Escopo administrativo |
| TTL | Tempo de vida em cache | Explica resultados antigos |
| Propagation | Efeito de cache/atualizacao ao longo do tempo | Mudancas nao aparecem igual em todo lugar |
| Delegation | NS aponta quem responde pela zona | Mostra dependencia |

### 6.4.3 Tipos de consulta

- **consulta direta**: voce pergunta a um resolvedor especifico.
- **consulta autoritativa**: voce pergunta ao nameserver autoritativo.
- **consulta recursiva**: o resolvedor faz a cadeia por voce.

```bash
# Example: recursive resolver answer
dig +short A example.org

# Example: ask a specific public resolver
dig @1.1.1.1 A example.org +short

# Example: query authoritative NS directly (public DNS info)
dig @a.iana-servers.net A example.org +short
```

### 6.4.4 Por que registrar o resolvedor

O mesmo nome pode retornar respostas diferentes por:

- CDN geo-distribuida;
- balanceamento;
- split-horizon DNS;
- cache expirando;
- mudanca em andamento.

Por isso, evidencias DNS devem incluir resolvedor e horario.

### 6.4.5 Limites eticos em DNS

Consultas DNS passivas sao normalmente de baixo impacto, mas isso nao autoriza:

- brute force massivo de subdominios;
- tentativas de zone transfer contra sistemas sem autorizacao;
- automacao agressiva que cause carga.

Neste manual, usamos consultas pontuais e defensivas.

---

## 6.5 Registros DNS principais

Conhecer os registros mais comuns evita conclusoes erradas e ajuda a definir o que coletar.

### 6.5.1 A e AAAA

- **A**: mapeia nome para IPv4.
- **AAAA**: mapeia nome para IPv6.

```bash
# Example: A and AAAA records
dig +short A example.org
dig +short AAAA example.org
```

Interpretacao defensiva:

- um dominio pode ter varios A/AAAA (balanceamento/CDN);
- ausencia de AAAA nao e problema por si;
- IP observado hoje pode mudar por TTL/CDN.

### 6.5.2 CNAME

CNAME cria alias de um nome para outro nome.

```bash
# Example: CNAME lookup
dig +short CNAME www.example.org
```

Exemplo de leitura:

```text
www.example.org -> example-cdn.provider.example.
```

Isso indica dependencia de terceiro. Nao indica vulnerabilidade automaticamente.

### 6.5.3 MX

MX define hosts que recebem email para o dominio.

```bash
# Example: MX records
dig +short MX example.org
```

Saida tipica:

```text
10 mail1.example.org.
20 mail2.example.org.
```

O numero e a prioridade (menor = preferencial).

Uso defensivo:

- identificar provedor de email;
- verificar consistencia com inventario;
- apoiar analise de SPF/DMARC.

### 6.5.4 TXT

TXT guarda texto. E usado para SPF, DMARC, DKIM, verificacoes e outras politicas.

```bash
# Example: TXT records
dig +short TXT example.org
```

Exemplos comuns (ilustrativos):

```text
"v=spf1 include:_spf.exampleprovider.com -all"
"google-site-verification=..."
```

Cuidado:

- TXT pode conter informacoes de verificacao que revelam fornecedores;
- nao trate token de verificacao como segredo exploravel; trate como dado de exposicao a avaliar.

### 6.5.5 NS

NS indica os nameservers autoritativos da zona.

```bash
# Example: NS records
dig +short NS example.org
```

Uso defensivo:

- identificar quem hospeda DNS;
- detectar delegacoes inesperadas;
- confirmar consistencia entre registrar e zona.

### 6.5.6 SOA

SOA (Start of Authority) traz metadados da zona.

```bash
# Example: SOA record
dig +short SOA example.org
```

Campos incluem serial, refresh, retry, expire, minimum. Para OSINT defensivo, o serial pode indicar mudanca de zona, mas nao deve ser superinterpretado.

### 6.5.7 PTR (reverse DNS)

PTR mapeia IP para nome (quando configurado).

```bash
# Example: reverse DNS lookup
dig +short -x 203.0.113.10
```

Nem todo IP tem PTR. E um PTR pode nao corresponder ao nome "esperado".

### 6.5.8 Tabela resumo

| Registro | Pergunta que responde | Exemplo de comando | Risco de interpretacao |
|---|---|---|---|
| A | Qual IPv4? | `dig +short A example.org` | IP muda/CDN |
| AAAA | Qual IPv6? | `dig +short AAAA example.org` | Ausencia != falha |
| CNAME | E alias de quem? | `dig +short CNAME www.example.org` | Cadeias longas/terceiros |
| MX | Quem recebe email? | `dig +short MX example.org` | Provedor != vulnerabilidade |
| TXT | Quais politicas/textos? | `dig +short TXT example.org` | Expor fornecedor/config |
| NS | Quem e autoritativo? | `dig +short NS example.org` | Terceirizacao normal |
| SOA | Metadados da zona | `dig +short SOA example.org` | Leitura tecnica limitada |
| PTR | IP aponta para nome? | `dig +short -x 203.0.113.10` | Nem sempre existe/combina |

### 6.5.9 Exemplo de coleta consolidada

```bash
# Example: collect core DNS records with timestamp
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
mkdir -p "$CASE_DIR/evidence/raw" "$CASE_DIR/logs"
TS="$(date -u +%Y%m%dT%H%M%SZ)"
DOMAIN="example.org"

{
  echo "timestamp_utc=$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "domain=$DOMAIN"
  echo "[A]"; dig +short A "$DOMAIN"
  echo "[AAAA]"; dig +short AAAA "$DOMAIN"
  echo "[MX]"; dig +short MX "$DOMAIN"
  echo "[TXT]"; dig +short TXT "$DOMAIN"
  echo "[NS]"; dig +short NS "$DOMAIN"
  echo "[SOA]"; dig +short SOA "$DOMAIN"
} | tee "$CASE_DIR/evidence/raw/${TS}_dns_core_${DOMAIN}.txt"
```

### 6.5.10 Registro do comando

```bash
# Example: append log entry
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
printf '%s | dns core collection | domain=example.org | tool=dig\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" >> "$CASE_DIR/logs/collection.log"
```

---

## 6.6 Certificate Transparency (CT logs)

Certificate Transparency e um conjunto de logs publicos de certificados TLS. E muito util para descobrir hostnames que apareceram em certificados.

### 6.6.1 Por que CT ajuda em OSINT defensivo

CT logs podem revelar:

- subdominios conhecidos publicamente;
- emissores de certificado usados;
- datas de emissao;
- presenca de nomes de ambientes (dev/staging), quando existem.

Isso ajuda inventario e exposure assessment.

### 6.6.2 O que CT nao prova

- que o host ainda esteja ativo;
- que o host esteja acessivel na internet;
- que o dono pretendia expor publicamente;
- que o dominio e seu (pode haver certificados antigos ou contextos especificos).

### 6.6.3 Consulta via crt.sh (exemplo)

`crt.sh` e uma interface publica muito usada para consultar CT. Como qualquer servico de terceiro, pode mudar formato, limitar taxa ou ficar indisponivel.

```bash
# Example: query CT logs for public names related to example.org
curl -sS "https://crt.sh/?q=%25.example.org&output=json" > /tmp/ct-example-org.json
jq -r '.[].name_value' /tmp/ct-example-org.json | sed 's/\*\.//g' | sort -u | head
```

### 6.6.4 Coleta mais controlada

```bash
# Example: save raw CT response and extract unique names
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
TS="$(date -u +%Y%m%dT%H%M%SZ)"
DOMAIN="example.org"

curl -sS --max-time 30 "https://crt.sh/?q=%25.${DOMAIN}&output=json" \
  > "$CASE_DIR/evidence/raw/${TS}_ct_${DOMAIN}.json"

jq -r '.[].name_value' "$CASE_DIR/evidence/raw/${TS}_ct_${DOMAIN}.json" \
  | tr '[:upper:]' '[:lower:]' \
  | sed 's/^\*\.//' \
  | sort -u > "$CASE_DIR/evidence/processed/${TS}_ct_${DOMAIN}_names.txt"

wc -l "$CASE_DIR/evidence/processed/${TS}_ct_${DOMAIN}_names.txt"
```

### 6.6.5 Campos uteis para analise

Dependendo da resposta, voce pode extrair:

- `name_value` (nomes/SANs);
- `issuer_name`;
- `not_before` / `not_after`;
- `common_name`.

```bash
# Example: summarize issuer and name
jq -r '.[] | [.issuer_name, .name_value, .not_before] | @tsv' /tmp/ct-example-org.json | head
```

### 6.6.6 Triagem de nomes CT

Ao revisar nomes de CT, classifique:

| Categoria | Exemplo | Acao defensiva |
|---|---|---|
| Esperado | `www.example.org` | Confirmar inventario |
| Esperado interno publico | `api.example.org` | Confirmar dono e finalidade |
| Suspeito/legado | `old-dev.example.org` | Validar se ainda existe |
| Fora de contexto | nome que nao parece do escopo | Investigar com cuidado |

### 6.6.7 Boas praticas com CT

```text
[ ] Registrar consulta e timestamp
[ ] Salvar JSON bruto
[ ] Deduplicar nomes
[ ] Validar nomes relevantes com DNS/HTTP
[ ] Nao assumir atividade apenas por presenca em CT
[ ] Respeitar rate limits do servico
```

---

## 6.7 ASN, IP e reverse DNS

Depois de resolver um nome para IP, o proximo passo defensivo e entender o contexto de rede.

### 6.7.1 O que e ASN

ASN (Autonomous System Number) identifica um sistema autonomo que anuncia rotas na internet. Em OSINT, ASN ajuda a entender em que bloco de rede um IP aparece.

Valor pratico:

- distinguir hosting de rede corporativa;
- identificar provedor/CDN;
- agrupar infraestrutura observada;
- priorizar investigações autorizadas.

Limitacoes:

- ASN nao identifica a empresa "dona do site" com certeza;
- muitos dominios ficam atras de CDN;
- IP compartilhado e comum.

### 6.7.2 Consultas de contexto de IP

Uma forma segura e usar consultas públicas e registradas. A disponibilidade de campos depende da fonte.

```bash
# Example: simple IP context via RDAP (public service)
curl -sS "https://rdap.org/ip/203.0.113.10" | jq '.handle, .name, .country, .type'
```

Para entender a rota/origem em termos gerais, voce pode consultar servicos publicos de looking glass/route info quando autorizados e disponiveis. Em ambientes corporativos, prefira fontes aprovadas.

### 6.7.3 Reverse DNS (PTR)

```bash
# Example: reverse DNS
dig +short -x 203.0.113.10
```

Interpretacao:

- PTR pode apontar para hostname do provedor;
- pode nao existir;
- pode nao bater com o dominio investigado.

### 6.7.4 Forward-confirmed reverse DNS (FCrDNS)

FCrDNS e uma verificacao simples:

1. IP -> PTR (nome)
2. nome -> IP

Se bater, ha mais consistencia. Se nao bater, nao e prova de malicia.

```bash
# Example: manual FCrDNS style check
IP="203.0.113.10"
PTR="$(dig +short -x "$IP" | head -n 1 | sed 's/\.$//')"
echo "PTR=$PTR"
if [ -n "$PTR" ]; then
  dig +short A "$PTR"
fi
```

### 6.7.5 Cuidado com CDN e WAF

CDNs e WAFs mudam a leitura de infraestrutura.

Sinais comuns:

- muitos dominios diferentes resolvendo para o mesmo IP;
- CNAME para provedor CDN;
- headers HTTP de CDN;
- ASN de grande provedor.

Conclusao correta:

```text
"O hostname resolve para infraestrutura de CDN no momento da coleta."
```

Conclusao errada:

```text
"Esse IP e o servidor de origem da empresa."
```

### 6.7.6 Tabela de interpretacao

| Observacao | Possivel explicacao | Nivel de confianca sem corroboracao |
|---|---|---|
| IP em ASN de cloud | Hospedagem cloud | Medio |
| IP em ASN de CDN | Entrega via CDN | Medio |
| PTR generico do provedor | Configuracao padrao | Baixo |
| PTR com nome da marca | Possivel ativo proprio | Medio (confirmar) |
| Mesmo IP para varios dominios | Hosting compartilhado/CDN | Alto para compartilhamento, baixo para atribuicao |

---

## 6.8 Passive DNS (conceitual)

Passive DNS e a observacao historica de resolucoes DNS coletadas por sensores/resolvedores, em vez de consultar o estado atual do DNS autoritativo.

### 6.8.1 O que passive DNS oferece

- historico de nomes -> IPs;
- historico de IPs -> nomes;
- primeira/ultima vez visto;
- frequencia aproximada (dependendo da fonte).

Isso pode ajudar em investigacoes defensivas autorizadas para:

- entender migracoes de infraestrutura;
- ver quando um dominio comecou a resolver para certo bloco;
- identificar padroes de infraestrutura reutilizada.

### 6.8.2 O que passive DNS nao oferece

- garantia de completude;
- verdade absoluta sobre propriedade;
- contexto de negocio;
- justificativa para bloquear sem revisao.

### 6.8.3 Fontes e acesso

Passive DNS normalmente vem de:

- plataformas comerciais;
- projetos comunitarios;
- sensores internos de uma organizacao.

Cada fonte tem cobertura diferente. O mesmo dominio pode aparecer em uma e nao em outra.

### 6.8.4 Cuidados de uso

```text
[ ] A fonte e permitida pela politica?
[ ] O acesso esta autorizado/licenciado?
[ ] Ha timestamp de first/last seen?
[ ] O dado foi corroborado com DNS atual?
[ ] A conclusao evita atribuicao precipitada?
```

### 6.8.5 Exemplo conceitual

```text
Observacao (passive DNS, fonte X):
- api.example.org resolveu para 203.0.113.10 entre 2026-01-02 e 2026-03-10
- api.example.org resolveu para 203.0.113.20 entre 2026-03-11 e 2026-12-18

Interpretacao defensiva:
- houve mudanca de infraestrutura no periodo observado.
- confirmar com logs internos/change records antes de concluir causa.
```

Nao use passive DNS para afirmar "foi comprometido" sem evidencia adicional.

---

## 6.9 Atribuicao cautelosa

Atribuicao e uma das areas mais perigosas de OSINT. Em infraestrutura, e comum encontrar relacoes e querer transforma-las em autoria.

### 6.9.1 Niveis de afirmacao

| Nivel | Linguagem recomendada | Exemplo |
|---|---|---|
| Observado | "foi observado resolvendo para" | `example.org -> 203.0.113.10` |
| Indicado | "os dados indicam" | dominio e certificado apontam para o mesmo nome |
| Provavel | "ha evidencia suficiente para considerar provavel" | varios registros e fonte proprietaria alinhada |
| Confirmado | "confirmado por fonte autoritativa" | registro interno/asset inventory validado |

### 6.9.2 Erros tipicos

| Erro | Correcao |
|---|---|
| "IP pertence a empresa X" | "IP esta em ASN/hosting usado por dominios da empresa X; atribuicao requer mais evidencia" |
| "Mesmo IP = mesmo dono" | "Mesmo IP pode ser CDN/hosting compartilhado" |
| "Certificado prova dono" | "Certificado prova emissao publica para nomes; titularidade exige validacao" |
| "PTR confirmou identidade" | "PTR e configuravel e pode ser generico" |

### 6.9.3 Modelo de confianca para relacoes

```yaml
relation:
  from: "example.org"
  to: "203.0.113.10"
  type: "resolves_to"
  observed_at_utc: "2026-12-18T12:00:00Z"
  source: "dig A example.org"
  confidence: "high"
  caveat: "May be CDN; ownership not inferred"
```

### 6.9.4 Checklist anti-atribuicao

```text
[ ] Separei observacao de interpretacao?
[ ] Verifiquei se ha CDN/hosting compartilhado?
[ ] Corroborei com mais de uma fonte independente?
[ ] Fonte proprietaria/autoritativa foi consultada quando possivel?
[ ] Evitei nomear pessoas ou empresas sem evidencia?
[ ] Registrei incerteza no relatorio?
```

---

## 6.10 Exemplos praticos com `dig`, `curl` e `jq`

Esta secao reune exemplos seguros e defensivos. Use apenas em dominios de exemplo ou ativos autorizados.

### 6.10.1 Exemplo 1 — Perfil DNS basico

Objetivo: documentar registros publicos essenciais de um dominio autorizado.

```bash
# Example: basic DNS profile
set -euo pipefail
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
mkdir -p "$CASE_DIR/evidence/raw" "$CASE_DIR/logs"
DOMAIN="example.org"
TS="$(date -u +%Y%m%dT%H%M%SZ)"

{
  echo "timestamp_utc=$(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "domain=$DOMAIN"
  for TYPE in A AAAA MX TXT NS SOA; do
    echo "===== $TYPE ====="
    dig +short "$TYPE" "$DOMAIN"
  done
} | tee "$CASE_DIR/evidence/raw/${TS}_dns_profile_${DOMAIN}.txt"

sha256sum "$CASE_DIR/evidence/raw/${TS}_dns_profile_${DOMAIN}.txt" | tee -a "$CASE_DIR/logs/hashes.sha256"
```

### 6.10.2 Exemplo 2 — Comparar resolvedores

Objetivo: entender se a resposta muda por resolvedor (CDN/cache).

```bash
# Example: compare DNS answers from public resolvers
DOMAIN="example.org"
for RESOLVER in 1.1.1.1 8.8.8.8 9.9.9.9; do
  echo "===== resolver=$RESOLVER ====="
  dig "@$RESOLVER" +short A "$DOMAIN"
done
```

Registre diferencas sem conclusao automatica.

### 6.10.3 Exemplo 3 — Minerar nomes de CT

Objetivo: descobrir hostnames publicos em CT logs e salvar evidencia.

```bash
# Example: CT-derived hostname list
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
DOMAIN="example.org"
TS="$(date -u +%Y%m%dT%H%M%SZ)"

curl -sS --max-time 30 "https://crt.sh/?q=%25.${DOMAIN}&output=json" \
  > "$CASE_DIR/evidence/raw/${TS}_ct_${DOMAIN}.json"

jq -r '.[].name_value' "$CASE_DIR/evidence/raw/${TS}_ct_${DOMAIN}.json" \
  | sed 's/^\*\.//' \
  | tr '[:upper:]' '[:lower:]' \
  | sort -u > "$CASE_DIR/evidence/processed/${TS}_ct_names.txt"
```

### 6.10.4 Exemplo 4 — Validar nomes com DNS

Objetivo: verificar quais nomes de CT resolvem no momento da coleta.

```bash
# Example: resolve names from CT output (small authorized set)
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
NAME_FILE="$CASE_DIR/evidence/processed/20261218T120000Z_ct_names.txt"

head -n 20 "$NAME_FILE" | while read -r name; do
  ip="$(dig +short A "$name" | head -n 1)"
  printf '%s\t%s\n' "$name" "${ip:-NO_A_RECORD}"
done | tee "$CASE_DIR/evidence/processed/ct-dns-validation.tsv"
```

Uso de `head -n 20` e intencional: evita varredura em massa.

### 6.10.5 Exemplo 5 — RDAP formatado com jq

Objetivo: registro estruturado de dominio/IP.

```bash
# Example: RDAP domain query with selected fields
curl -sS "https://rdap.org/domain/example.org" \
  | jq '{handle: .ldhName, status: .status, nameservers: [.nameservers[]?.ldhName], events: [.events[]? | {action, date}]}'
```

Cuidado: eventos/datas nao provam titularidade operacional.

### 6.10.6 Exemplo 6 — Reverse DNS controlado

Objetivo: documentar PTR para IPs obtidos de registros A.

```bash
# Example: PTR for known IPs
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
dig +short A example.org | head -n 5 | while read -r ip; do
  ptr="$(dig +short -x "$ip" | head -n 1)"
  printf '%s\t%s\n' "$ip" "${ptr:-NO_PTR}"
done | tee "$CASE_DIR/evidence/processed/reverse-dns.tsv"
```

### 6.10.7 Exemplo 7 — Headers HTTP publicos

Objetivo: coletar headers de servico publico, sem autenticacao.

```bash
# Example: public HTTP header collection
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-030"
TS="$(date -u +%Y%m%dT%H%M%SZ)"
curl -sSI --max-time 15 https://example.org \
  | tee "$CASE_DIR/evidence/raw/${TS}_http_headers_example-org.txt"
```

Use apenas para avaliar exposicao publica. Nao explore a aplicacao.

### 6.10.8 Exemplo 8 — Resumo JSON de DNS

Objetivo: transformar saidas simples em um registro estruturado.

```python
# Safe example: structure DNS observations from a small authorized input
import json
from datetime import datetime, timezone

domain = "example.org"
records = {
    "A": ["203.0.113.10"],
    "MX": ["10 mail.example.org."],
    "NS": ["a.iana-servers.net."],
    "source": "example authorized DNS collection",
}

entry = {
    "case_id": "CASE-2026-030",
    "domain": domain,
    "collected_at_utc": datetime.now(timezone.utc).isoformat(),
    "records": records,
    "confidence": "high",
    "caveat": "DNS state can change and may be CDN-backed.",
}

with open("dns-observation.json", "w", encoding="utf-8") as fh:
    json.dump(entry, fh, ensure_ascii=False, indent=2)

print("wrote dns-observation.json")
```

---

## 6.11 Caso hipotetico autorizado: inventario de dominio

### 6.11.1 Cenario

Uma empresa autorizou uma avaliacao defensiva do dominio `example.org`. O objetivo e identificar ativos publicos basicos e possiveis inconsistencias de inventario.

```yaml
case_id: CASE-2026-031
objective: "Map public DNS/CT exposure for example.org"
authorization: "SEC-TICKET-310"
in_scope:
  - "example.org"
  - "*.example.org (publicly observable names only)"
out_of_scope:
  - "active scanning"
  - "authentication attempts"
  - "vulnerability exploitation"
  - "brute-force subdomain enumeration"
```

### 6.11.2 PIRs

```text
PIR-1: Quais registros DNS publicos existem para example.org?
PIR-2: Quais hostnames aparecem em CT logs?
PIR-3: Quais IPs estao associados a hostnames relevantes no momento da coleta?
PIR-4: Quais achados merecem validacao de inventario?
```

### 6.11.3 Execucao resumida

```bash
# Example: authorized DNS/CT baseline
CASE_ID="CASE-2026-031"
BASE="$HOME/osint-lab/cases/$CASE_ID"
mkdir -p "$BASE"/{notes,logs,evidence/raw,evidence/processed,reports}

printf '%s\n' 'Objective: map public DNS/CT exposure for example.org' > "$BASE/notes/objective.md"
printf '%s\n' 'Out of scope: active scanning, login attempts, exploitation' > "$BASE/notes/scope.md"

dig +short A example.org | tee "$BASE/evidence/raw/dns-a.txt"
dig +short MX example.org | tee "$BASE/evidence/raw/dns-mx.txt"
dig +short TXT example.org | tee "$BASE/evidence/raw/dns-txt.txt"
dig +short NS example.org | tee "$BASE/evidence/raw/dns-ns.txt"

curl -sS --max-time 30 "https://crt.sh/?q=%25.example.org&output=json" > "$BASE/evidence/raw/ct.json"
jq -r '.[].name_value' "$BASE/evidence/raw/ct.json" | sed 's/^\*\.//' | sort -u > "$BASE/evidence/processed/ct-names.txt"
```

### 6.11.4 Achados hipoteticos

```markdown
| Finding | Evidence | Confidence | Recommendation |
|---|---|---|---|
| A record observed for apex domain | dns-a.txt | High | Confirm expected in inventory |
| MX points to third-party provider | dns-mx.txt | High | Confirm contract/owner |
| CT lists `dev.example.org` | ct-names.txt | Medium | Validate if still active; remove stale DNS if unused |
| PTR not configured for observed IP | reverse-dns.tsv | Medium | Evaluate operational need |
```

### 6.11.5 Linguagem do relatorio

Correto:

```text
O hostname dev.example.org apareceu em CT logs e deve ser validado pelo time de ativos.
```

Incorreto:

```text
O hostname dev.example.org e vulneravel.
```

---

## 6.12 Erros comuns em DNS/CT OSINT

### 6.12.1 Erros tecnicos

| Erro | Consequencia | Correcao |
|---|---|---|
| Nao registrar resolvedor | Resultado nao reproduzivel | Incluir resolvedor no log |
| Ignorar TTL/cache | Conclusao sobre estado antigo | Consultar mais de uma fonte |
| Assumir que A record = origem | Erro com CDN | Verificar CNAME/ASN/headers |
| Interpretar TXT sem contexto | Falsa seguranca | Validar politica com dono |
| Usar wildcard CT sem dedupe | Lista inflada | Normalizar e deduplicar |
| Nao salvar JSON bruto | Perda de contexto | Salvar raw antes de processar |

### 6.12.2 Erros de interpretacao

```text
Errado: "PTR da marca prova que o IP e deles."
Certo: "PTR contem nome compativel; confirmar com fonte autoritativa."

Errado: "CT mostrou subdominio, entao ele esta ativo."
Certo: "CT mostrou nome em certificado; validar DNS/HTTP."

Errado: "Mesmo ASN = mesma empresa."
Certo: "Mesmo ASN indica provedor/rede compartilhada; atribuicao exige mais."
```

O ultimo exemplo acima contem caractere indevido; forma correta:

```text
Certo: "Mesmo ASN indica provedor/red shared; atribuicao exige mais."
```

Versao em PT-BR sem termo misto:

```text
Certo: "Mesmo ASN indica uso do mesmo provedor de rede; atribuicao exige mais."
```

### 6.12.3 Erros eticos

- tentar zone transfer sem autorizacao;
- enumerar subdominios em alto volume sem necessidade;
- usar resultados para atacar sistemas;
- publicar dados de infrastructura de terceiros com tom acusatorio.

Correcao:

```text
Coleta passiva, escopo escrito, registro de evidencia e linguagem proporcional.
```

---

## 6.13 Checklists

### 6.13.1 Antes da coleta

```text
[ ] Dominio/escopo autorizado definido
[ ] PIRs escritos
[ ] Ferramentas instaladas e versoes registradas
[ ] Pasta de caso criada
[ ] Politica de rate/volume definida
[ ] Regras de privacidade definidas
```

### 6.13.2 Durante a coleta

```text
[ ] WHOIS/RDAP salvo com timestamp
[ ] Registros DNS consultados e salvos
[ ] Resolvedor registrado quando relevante
[ ] CT JSON bruto salvo
[ ] Nomes deduplicados em arquivo processado
[ ] IPs e PTR documentados com cautela
[ ] Comandos registrados no log
```

### 6.13.3 Analise

```text
[ ] Fato separado de inferencia
[ ] CDN/hosting compartilhado considerado
[ ] Corroboracao entre fontes verificada
[ ] Nivel de confianca atribuido
[ ] Possiveis falsos positivos listados
[ ] Nenhuma atribuicao pessoal/empresarial sem base
```

### 6.13.4 Relatorio

```text
[ ] Resumo responde aos PIRs
[ ] Cada achado tem evidencia
[ ] Limitacoes explicadas
[ ] Linguagem proporcional usada
[ ] Recomendacoes defensivas claras
[ ] Dados sensiveis mascarados
```

---

## 6.14 Exercicos

1. Consulte, em ambiente autorizado, registros A, MX, TXT e NS de `example.org` e salve cada saida.
2. Compare A record usando dois resolvedores publicos e explique possiveis diferencas.
3. Consulte CT logs para `example.org`, deduplique os nomes e classifique 10 resultados.
4. Para um IP obtido, consulte RDAP e reverse DNS. Escreva tres possiveis explicacoes antes de concluir.
5. Transforme uma saida `dig` em um registro YAML com `confidence` e `caveat`.
6. Explique por que `PTR` sozinho nao prova titularidade.
7. Escreva um paragrafo de relatorio usando linguagem cautelosa para um nome descoberto em CT.
8. Descreva um limite etico que deve ser respeitado durante enumeracao passiva.

---

## 6.15 Referencias

- RFC 1034/1035 — Domain Names: Concepts and Facilities / Implementation and Specification.
- RFC 8482 — Providing DNS Data over HTTPS (DOH conceitual, quando aplicavel).
- RFC 7483 — JSON Responses for RDAP.
- RFC 9162 — Certificate Transparency Version 2.0.
- crt.sh — https://crt.sh/
- RDAP bootstrap — https://data.iana.org/rdap/dns.json
- ICANN — WHOIS/RDAP overview: https://www.icann.org/resources/pages/whois-2012-02-25-en
- Cloudflare Learning — DNS basics: https://www.cloudflare.com/learning/dns/
- NIST SP 800-150 — Cyber Threat Information Sharing (correlacao e confianca).

### Leituras relacionadas neste repositorio

- `docs/osint-manual/01-fundamentos-osint.md`
- `docs/osint-manual/04-laboratorio-ferramentas-base.md`
- `docs/osint-manual/05-busca-avancada-google-dorking.md`

### Nota final

Dominios, DNS e infraestrutura fornecem algumas das pistas mais uteis do OSINT defensivo. Tambem estao entre as mais mal interpretadas. Registre o que observou, separe o que inferiu e trate atribuicao como conclusao final, nunca como ponto de partida.

## 6.16 Revisao final do capitulo

Antes de avancar, confirme:

```text
[ ] Entendi a diferenca entre observar DNS e atribuir propriedade
[ ] Consigo consultar A, MX, TXT, CNAME, NS e SOA com dig
[ ] Registro resolvedor e timestamp nas evidencias DNS
[ ] Trato WHOIS/RDAP como dado de registro, nao prova operacional
[ ] Uso CT logs para pistas de hostnames, nao para afirmar atividade
[ ] Considero CDN/hosting compartilhado antes de concluir
[ ] Uso passive DNS de forma conceitual e cautelosa
[ ] Evito brute force, zone transfer e coleta agressiva
[ ] Meu relatorio separa fato, inferencia e recomendacao
```

### 6.16.1 Frases para levar

```text
Ferramenta gera pista. Analista gera conclusao.
DNS e estado observado; atribuicao e processo de evidencia.
Se nao foi registrado, nao foi reproduzido.
Se nao foi corroborado, nao foi confirmado.
```
