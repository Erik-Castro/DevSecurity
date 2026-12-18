---
layout: default
title: "07-superficie-web-arquivos"
---

# Capitulo 7 — Superficie Web e Arquivos Publicos

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Definir superficie web publica e distinguir observacao passiva de interacao ativa.
- Interpretar robots.txt e sitemap.xml sem transformar pistas em autorizacao.
- Ler headers HTTP publicos e compreender limites de interpretacao por CDN e proxy.
- Identificar tecnologias a partir de sinais visiveis sem executar varreduras intrusivas.
- Localizar arquivos indexados publicamente com criterio e minimizacao.
- Usar caches e arquivos historicos com cuidado com frescor e contexto.
- Avaliar links quebrados e redirecionamentos como parte do inventario defensivo.
- Registrar evidencias com rastreabilidade, hash e registro de decisao.
- Validar achados com corroboracao e niveis de confianca proporcionais.
- Encaminhar exposicoes para remediacao por canais responsaveis.
- Reconhecer limites eticos e legais da coleta de superficie web.
- Produzir um relatorio defensivo sem expor dados desnecessarios.

---

## 7.1 O que e superficie web publica

Superficie web publica e o conjunto de paginas, arquivos, cabecalhos, redirecionamentos e metadados que qualquer pessoa pode observar sem autenticacao, sem acesso privilegiado e sem burlar controles. Ela e uma parte da superficie de ataque, mas nao e a totalidade dela.

### 7.1.1 Definicao operacional

Para fins deste manual, superficie web publica inclui:

- paginas HTML acessiveis sem login;
- arquivos estaticos servidos publicamente, como PDF, DOCX, XLSX, CSV, TXT e imagens;
- respostas HTTP e seus cabecalhos;
- robots.txt, sitemap.xml, manifests e arquivos de metadata publicados;
- redirecionamentos e links quebrados visiveis em paginas publicas;
- versoes arquivadas publicamente desses mesmos recursos;
- sinais de tecnologia expostos no conteudo publico.

Nao inclui:

- Areas autenticadas;
- paineis administrativos protegidos por login;
- arquivos privados obtidos por credencial de terceiro;
- conteudo de areas restritas mesmo que "publico" para alguns usuarios;
- sistemas acessados por exploracao de falha;
- respostas obtidas por meio de bypass de controle de acesso.

A linha divisoria e simples: se e preciso enganar, forcar, autenticar sem autorizacao ou explorar algo para obter o dado, a acao sai do escopo de OSINT etico descrito neste livro.

### 7.1.2 Por que a superficie web importa para defesa

A superficie web e uma das visoes mais baratas e seguras de uma organizacao. Ela responde perguntas como:

| Pergunta | Valor defensivo | Achado tipico |
|---|---|---|
| Quais paginas publicas existem? | Inventario de ativos web | Subdominio esquecido |
| Quais arquivos foram publicados? | Reducao de exposicao acidental | PDF com emails internos |
| Quais tecnologias estao visiveis? | Priorizacao de patches e configuracao | Cabecalho de servidor antigo |
| Quais links estao quebrados? | Higiene e continuidade de servico | Link para dominio expirado |
| O que mudou ao longo do tempo? | Deteccao de alteracao nao autorizada | Pagina alterada em cache antigo |

### 7.1.3 Superficie web nao e sentenca de vulnerabilidade

Um achado de superficie web e uma observacao, nao uma prova de comprometimento. Um cabecalho ausente pode indicar uma decisao de arquitetura. Um arquivo indexado pode ser intencional. Um subdominio publico pode ser de terceiro contratado.

```text
Observacao: "cabecalho X-Frame-Options ausente em https://exemplo.org"
Interpretacao correta: "configuracao pode ser revisada"
Interpretacao incorreta: "site e vulneravel a cliquejacking"
```

Mantenha a linguagem proporcional. O capitulo 1 definiu os niveis de confianca; aqui eles sao aplicados a artefatos web.

### 7.1.4 Relacao com os capitulos anteriores

Este capitulo depende de:

- capitulo 2: PIRs, escopo, criterios de parada e plano de coleta;
- capitulo 3: OPSEC do investigador e isolamento de ambiente;
- capitulo 5: operadores de busca responsaveis;
- capitulo 6: dominios, DNS e certificados como fontes complementares.

Se ainda nao escreveu um escopo, volte ao capitulo 2 antes de continuar.

---

## 7.2 Escopo, autorizacao e limites antes de comecar

A coleta de superficie web pode ser legitima sem autorizacao especifica quando eh passiva, publica e proporcional. Ainda assim, um escopo escrito protege o analista e o requisitante.

### 7.2.1 Declaracao minima de escopo

```yaml
case_id: "CASE-OSINT-WEB-007"
objective: "Inventory public web exposure of exemplo.org for defensive remediation"
authorized_by: "security ticket SEC-2026-207"
scope:
  domains:
    - "exemplo.org"
    - "www.exemplo.org"
  sources:
    - "public HTTP responses"
    - "public search index"
    - "public web archive"
out_of_scope:
  - "authenticated areas"
  - "private messages"
  - "credential testing"
  - "vulnerability exploitation"
rules:
  - "no login attempts"
  - "no brute force or credential stuffing"
  - "no bypass of access controls"
  - "no active scanning beyond normal page requests"
privacy:
  - "collect only fields required by PIRs"
  - "mask personal data in reports"
stop_conditions:
  - "sensitive personal data found"
  - "request for abusive action"
  - "platform rate limit reached"
```

### 7.2.2 Regras de ouro da superficie web

```text
[ ] Ler e observar e permitido.
[ ] Autenticar com credencial de terceiro nao e permitido.
[ ] Testar senhas, credential stuffing ou brute force nunca faz parte do caso.
[ ] Burlar CAPTCHA, login ou qualquer controle de acesso esta fora de escopo.
[ ] Explorar falha encontrada nao e OSINT.
[ ] Nao interagir com pessoas para obter informacao neste modulo.
[ ] Nao publicar dados pessoais encontrados em arquivos publicos.
```

### 7.2.3 Criterios de parada

Pare a coleta quando:

- todos os PIRs obrigatorios estiverem respondidos;
- duas consultas seguidas nao trouxerem informacao nova;
- o volume de requisicoes causar lentidao ou bloqueio;
- aparecer dado pessoal sensivel sem relacao com o objetivo;
- o pedido original comecar a derivar para pessoas ou sistemas privados.

Pare imediatamente e escale se houver pedido de doxxing, uso de credenciais, exploracao ou exposicao de vitimas.

### 7.2.4 Checklist pre-coleta

```text
[ ] Objetivo escrito em uma frase
[ ] Aprovador identificado
[ ] Dominios e fontes listados
[ ] Fora de escopo explicito
[ ] PIRs priorizados
[ ] Metodo de registro definido
[ ] Regras de privacidade definidas
[ ] TLP definido
[ ] Ambiente de trabalho isolado conforme capitulo 3
```

---

## 7.3 robots.txt e sitemap.xml como pistas controladas

robots.txt e sitemap.xml sao arquivos publicos com propositos diferentes. Saber ler sem supervalorizar e uma habilidade basica de footprinting responsavel.

### 7.3.1 O que robots.txt diz

robots.txt e um arquivo de instrucoes para crawlers. Ele pode indicar diretorios que o proprietario preferiu nao indexar e, as vezes, apontar para sitemaps.

Exemplo hipotetico e seguro:

```text
User-agent: *
Disallow: /private-area/
Disallow: /tmp-uploads/
Allow: /public/

Sitemap: https://exemplo.org/sitemap.xml
```

Leitura correta:

- `/private-area/` e um caminho que o proprietario pediu para nao rastrear;
- `/tmp-uploads/` pode indicarea area temporaria que merece revisao interna;
- `Sitemap` aponta para um indice publico.

### 7.3.2 O que robots.txt nao diz

| Afirmacao | Status | Motivo |
|---|---|---|
| "Disallow significa secreto" | Falso | E uma solicitacao a crawlers, nao controle de acesso |
| "Permitido crawl e permitido acesso irrestrito" | Falso | ToS e leis continuam valendo |
| "Lista completa de diretorios" | Falso | Pode haver caminhos nao listados |
| "Ausencia de robots autoriza varredura" | Falso | Ausencia nao e permissao para agir de forma agressiva |

### 7.3.3 Leitura segura com ferramenta comum

```bash
# Example: read a public robots.txt once, with a clear user agent
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-WEB-007"
mkdir -p "$CASE_DIR/evidence" "$CASE_DIR/logs"

LOG="$CASE_DIR/logs/collection.log"
{
  echo "===== $(date -Iseconds) robots.txt ====="
  curl -sS --max-time 10 -A "OSINT-Class-Exercise" https://exemplo.org/robots.txt
  echo
  echo "===== $(date -Iseconds) sitemap head ====="
  curl -sS --max-time 10 -A "OSINT-Class-Exercise" https://exemplo.org/sitemap.xml | head -n 30
} >> "$LOG"

sha256sum "$LOG" > "$LOG.sha256"
```

Este comando faz uma requisicao normal a um arquivo publico. Nao testa credenciais, nao explorationa endpoints e nao tenta burlar limites.

### 7.3.4 Sitemap.xml e variantes

Sitemaps podem aparecer como:

- `sitemap.xml`;
- `sitemap_index.xml`;
- arquivos referencedados por `Sitemap:` no robots.txt;
- versoes compactadas em `sitemap.xml.gz`.

Um sitemap util para defesa traz URLs, datas de modificacao e prioridade. Ele ajuda a montar inventario, mas nao garante que o conteudo ainda exista.

### 7.3.5 Interpretacao responsavel de entradas

```yaml
finding_id: "F-007-ROBOTS"
source: "https://exemplo.org/robots.txt"
observed: "Disallow: /tmp-uploads/"
interpretation: "Owner requested crawler avoidance for paths; no access attempted"
confidence: "high for file content, low for content behind path"
action: "Ask asset owner to review whether temporary upload area is needed"
```

A ultima linha e a mais importante: o encaminhamento e para o responsavel, nao para a exploracao.

---

## 7.4 Headers HTTP e metadados de resposta

Cabecalhos HTTP sao observaveis em respostas publicas. Eles ajudam a descrever configuracao, mas podem ser alterados por camadas intermediarias.

### 7.4.1 Campos uteis em uma primeira leitura

| Cabecalho | Pergunta que ajuda a responder | Cuidado |
|---|---|---|
| `Server` | Qual servidor foi declarado? | Pode ser mascarado por proxy |
| `X-Powered-By` | Qual runtime foi declarado? | Pode ser desatualizado |
| `Content-Type` | Que tipo de conteudo foi servido? | Pode divergir do conteudo real |
| `Content-Length` | Qual o tamanho declarado? | Pode mudar por compressao |
| `Cache-Control` | Como o recurso pode ser cacheado? | Politica de CDN pode sobrescrever |
| `Content-Security-Policy` | Ha politica de scripts declarada? | Ausencia nao prova explorabilidade |
| `Strict-Transport-Security` | Ha declaracao de HSTS? | Configuracao pode ser parcial |
| `X-Content-Type-Options` | Ha protecao contra sniffing declarada? | Contexto importa |
| `Location` | Para onde ha redirecionamento? | Pode ser dinamico |
| `Set-Cookie` | Ha cookie de sessao em pagina publica? | Nao usar cookie para autenticar |

### 7.4.2 Exemplo de comando unico e limitado

```bash
# Example: capture headers for one public URL
URL="https://www.exemplo.org/"
curl -sSI --max-time 10 -A "OSINT-Class-Exercise" "$URL" | tee "$CASE_DIR/evidence/EV-007-001-headers.txt"
```

Observe o uso de `tee`: a saida vai para o terminal e para o arquivo de evidencia. Isso facilita revisao posterior.

### 7.4.3 Interpretacao cautelosa

Cenario hipotetico:

```text
Resposta observada:
Server: nginx
X-Powered-By: PHP/8.1
Via: proxy-publico

Interpretacao possivel:
- A aplicacao pode usar PHP atraves de proxy.
- O cabecalho Server pode refletir o proxy, nao o backend.
- A versao declarada pode ser intencionalmente generica.

Nao concluir:
- "Servidor vulneravel".
- "Versao exata do backend confirmada".
- "Paineil administrativo existe".
```

### 7.4.4 Registro de evidencia de cabecalho

```yaml
evidence_id: "EV-007-001"
type: "http_headers"
url: "https://www.exemplo.org/"
method: "curl -sSI --max-time 10"
collected_at: "2026-12-18T10:05:00Z"
tool_version: "curl 8.x"
notes: "Single request; no authentication; no payloads"
sha256: "to_be_filled_after_hash"
```

### 7.4.5 Erros frequentes na leitura de headers

| Erro | Correcao |
|---|---|
| Tratar `Server` como verdade absoluta | Registrar como declaracao observada |
| Repetir requisicoes diversas vezes | Uma requisicao costuma bastar |
| Testar respostas a payloads | Isso sai de observacao e vira teste ativo |
| Guardar cookies de sessao | Descartar cookies; nao usar para acesso |
| Ignorar data da coleta | Sempre registrar timestamp |

---

## 7.5 Identificacao de tecnologias a partir de fontes publicas

Tecnologias visiveis ajudam a priorizar acoes de configuracao. Elas nao devem ser usadas como gatilho para exploracao.

### 7.5.1 Sinais visiveis e seguros

- Nome do servidor em cabecalho publico.
- Comentarios em HTML que a organizacao publicou.
- Nomes de arquivos estaticos.
- Bibliotecas referenciadas em paginas publicas.
- Extensoes de URL visiveis.
- Formatos de erro exibidos em paginas publicas.
- Metadados de documentos publicados.

### 7.5.2 O que nao fazer com tecnologias identificadas

```text
Nao fazer:
- testar exploracoes conhecidas;
- enviar payloads para parametros;
- usar a tecnologia para tentar autenticacao;
- publicar lista de versoes com linguagem de "alvo vulneravel".

Fazer:
- registrar a tecnologia como informacao observada;
- associar a confianca e data;
- encaminhar ao time de ativos para validacao;
- sugerir revisao de configuracao e inventario.
```

### 7.5.3 Tabela de inventario de tecnologias

| ID | Observacao | Fonte | Confianca | Acao defensiva |
|---|---|---|---|---|
| T-01 | Servidor declarado como nginx | Header `Server` | Media | Confirmar com time de infraestrutura |
| T-02 | Biblioteca frontend referenciada em HTML | Pagina publica | Alta | Verificar politica de atualizacao |
| T-03 | Extensao `.php` em URLs publicas | Pagina publica | Media | Validar padrao de rotas |
| T-04 | Formato de erro generico | Pagina 404 publica | Baixa | Revisar exposicao de detalhes internos |

### 7.5.4 Sobre fingerprinting ativo

Fingerprinting ativo significa enviar requisicoes projetadas para provocar respostas peculiares de determinada tecnologia. Mesmo sem payload malicioso, isso aumenta volume e pode ser interpretado como teste. Neste capitulo, prefira observacao passiva e leitura de paginas publicas.

```text
Regra pratica:
Se a acao existe apenas para "descobrir a versao exata", pergunte se essa versao
realmente responde ao PIR. Na maioria dos casos, a resposta e nao.
```

### 7.5.5 Ligacao com o capitulo de codigo

Quando a superficie web apontar para repositorios publicos ou arquivos de configuracao, trate como novo escopo. O capitulo 12 cobre codigo e cadeia de suprimentos com regras proprias. Nao comece essa coleta sem atualizar o plano.

---

## 7.6 Arquivos indexados e exposicao acidental

Arquivos publicos indexados sao uma das fontes mais comuns de exposicao acidental. O objetivo e identificar a exposicao, nao explorar seu conteudo.

### 7.6.1 Categorias de arquivos publicos

| Categoria | Exemplo | Risco principal | Acao correta |
|---|---|---|---|
| Documentos institucionais | PDF de relatorio | Dados internos em versao errada | Validar e corrigir publicacao |
| Planilhas publicas | CSV de agenda | Emails corporativos desnecessarios | Remover campos |
| Apresentacoes | PPTX de evento | Nomes de sistemas internos | Revisar antes de publicar |
| Arquivos de texto | TXT de log de teste | Caminhos e usuarios internos | Retirar do servidor publico |
| Imagens | Captura de tela publica | Informacao sensivel visivel | Recortar ou substituir |
| Backup acidental | Arquivo ZIP antigo | Copia de conteudo restrito | Isolar e notificar responsavel |

### 7.6.2 Busca controlada em indice publico

Use consultas simples e registradas. Evite multiplicar consultas sem necessidade.

```text
Consulta generica segura:
site:exemplo.org filetype:pdf

Consulta refinada para inventario:
site:exemplo.org "relatorio anual" filetype:pdf

Consulta para revisao de documento corporativo:
site:exemplo.org "interno" filetype:pdf
```

Cada consulta deve ter:

- finalidade ligada a um PIR;
- data e hora;
- mecanismo de busca usado;
- numero de resultados relevantes revisados;
- criterio de parada.

### 7.6.3 Exemplo de registro de consulta

```yaml
evidence_id: "EV-007-002"
query: "site:exemplo.org filetype:pdf"
engine: "public web search"
collected_at: "2026-12-18T10:12:00Z"
results_reviewed: 12
relevant_results: 3
stop_reason: "no new relevant result after two query variants"
notes: "Only metadata and titles recorded; no bulk download"
```

### 7.6.4 Como descrever um achado sem expor

```text
Descricao inadequada:
"Encontrei o PDF completo com os emails de todos os funcionarios no diretorio /tmp-uploads/."

Descricao adequada:
"Foi identificado um PDF indexado publicamente com tres enderecos corporativos em campo de autoria.
Os enderecos foram mascarados no relatorio. O link foi encaminhado ao responsavel pela publicacao."
```

### 7.6.5 Minimizacao de dados em arquivos publicos

Antes de baixar qualquer arquivo, pergunte:

1. O arquivo e necessario para responder ao PIR?
2. O conteudo contem dados pessoais?
3. Posso registrar apenas o titulo, a URL e um hash?
4. Existe risco de guardar copia desnecessaria?
5. O prazo de retencao ja foi definido?

Se a resposta para a pergunta 1 for "nao", nao baixe.

### 7.6.6 Exemplo de fluxo minimo

```bash
# Example: save only response metadata, not the full file
URL="https://exemplo.org/docs/public-report.pdf"
curl -sSI --max-time 10 -A "OSINT-Class-Exercise" "$URL" \
  > "$CASE_DIR/evidence/EV-007-003-pdf-headers.txt"

printf '%s\n' "Decision: full file not downloaded; only headers retained." \
  >> "$CASE_DIR/logs/decisions.log"
```

---

## 7.7 Caches, arquivos historicos e mudanca de contexto

Uma pagina publica de hoje pode ter tido conteudo diferente ontem. Arquivos historicos ajudam a entender evolucao, mas exigem cuidado extra com contexto.

### 7.7.1 O que sao caches e arquivos publicos

- **Cache de busca**: copia de pagina mantida por mecanismo de busca.
- **Arquivo web (web archive)**: registro historico de paginas publicas.
- **Cache de CDN**: copia temporaria servida por rede de distribuicao.
- **Copia local**: snapshot salvo pelo proprio analista.

Todos sao fontes secundarias. Registre sempre a data original e a data de acesso.

### 7.7.2 Exemplo de consulta responsavel

```text
Ferramenta: servico publico de arquivo web
Acao: consultar versao arquivada de pagina institucional publica
Finalidade: verificar se determinado aviso estaba publicado em data especifica
Restricao: nao baixar versoes em massa; nao usar para vigiar pessoas; registrar snapshot relevante
```

Prefira descrever o procedimento em linguagem natural quando a ferramenta mudar de versao. Isso mantem o capitulo util por mais tempo.

### 7.7.3 Frescor e versoes

| Situacao | Risco | Conduta |
|---|---|---|
| Pagina antiga com aviso removido | Conclusao sobre situacao atual errada | Marcar como historico |
| Cache de busca desatualizado | Titulo diferente do atual | Comparar com fonte atual |
| Copia em CDN | Conteudo regional diferente | Registrar regiao observada |
| Snapshot do analista | Mudanca posterior sem aviso | Registrar hash e timestamp |

### 7.7.4 Evidence de arquivo historico

```yaml
evidence_id: "EV-007-004"
source_type: "public web archive"
original_url: "https://exemplo.org/avisos"
original_capture_date: "2025-03-14"
access_date: "2026-12-18T10:20:00Z"
purpose: "confirm publication date of public notice"
confidence: "medium"
notes: "Historical context only; current page differs"
sha256: "to_be_filled_after_hash"
```

### 7.7.5 Limitacoes eticas

Arquivos historicos nao autorizam:

- reconstruir vida privada de pessoa;
- acompanhar mudancas de comportamento individual;
- vigiar rotina ou localizacao de terceiros;
- publicar versoes antigas para constrangimento.

Use arquivos para contexto institucional, verificacao de fatos publicos e defesa de dominio.

---

## 7.8 Links quebrados, redirecionamentos e conteudo fantasma

Links quebrados e redirecionamentos fazem parte do inventario web. Eles podem indicar servico descontinuado, dominio expirado ou conteudo movido sem atualizacao.

### 7.8.1 Tipos de links problematicos

| Tipo | Sintoma | Interpretacao defensiva |
|---|---|---|
| 404 interno | Link para pagina removida | Atualizar navegacao |
| 410 | Recurso removido permanentemente | Corrigir referencias |
| 301/302 | Redirecionamento | Verificar destino e periodicidade |
| Dominio expirado | Link para dominio sem dono conhecido | Risco de redirecionamento abusivo |
| Conteudo misto | HTTPS referencia HTTP | Revisar configuracao |
| Loop de redirecionamento | Ciclo entre paginas | Corrigir regra de rota |
| Link externo antigo | Pagina de terceiro mudou | Revisar referencia |

### 7.8.2 Verificacao segura de status

```bash
# Example: check status codes for a short list of known public URLs
URL_LIST="$CASE_DIR/notes/public-urls.txt"

while IFS= read -r url; do
  status=$(curl -sS -o /dev/null -w "%{http_code}" --max-time 10 -A "OSINT-Class-Exercise" "$url")
  printf '%s %s\n' "$status" "$url"
done < "$URL_LIST" | tee "$CASE_DIR/evidence/EV-007-005-status.txt"
```

Limites:

- usar apenas URLs ja conhecidas e publicas;
- nao derivar novos caminhos a partir de respostas;
- nao repetir a verificacao em massa;
- parar se o servidor sinalizar bloqueio ou lentidao.

### 7.8.3 Codigos mais comuns

| Codigo | Significado resumido | Acao |
|---|---|---|
| 200 | Resposta normal | Registrar como referencia |
| 301 | Movido permanentemente | Atualizar link interno |
| 302 | Movido temporariamente | Verificar se e intencional |
| 403 | Acesso recusado | Nao tentar burlar |
| 404 | Nao encontrado | Corrigir referencia |
| 410 | Removido | Remover link |
| 429 | Muitas requisicoes | Parar e aguardar decisao |
| 500 | Erro interno | Notificar responsavel sem testar payloads |

### 7.8.4 Conteudo fantasma

"Conteudo fantasma" e material que ainda aparece em indice, cache ou link antigo, mas nao existe mais no site atual. Exemplos: comunicado removido, pagina de evento encerrado, arquivo renomeado.

Conduta correta:

```text
1. Registrar a fonte que ainda mostra o conteudo.
2. Verificar a pagina atual uma vez.
3. Classificar como historico ou desatualizado.
4. Nao usar como evidencia de situacao vigente.
5. Encaminhar ao dono do conteudo se houver risco de confusao.
```

---

## 7.9 Rastreabilidade de evidencias

Rastreabilidade e a capacidade de reconstruir como cada achado foi obtido. Sem ela, o relatorio perde valor.

### 7.9.1 Registro minimo por evidencia

Todo item de evidencia deve conter:

- identificador unico;
- URL ou fonte;
- metodo e ferramenta;
- versao da ferramenta, quando possivel;
- data e hora com fuso;
- finalidade ligada ao PIR;
- observacoes de limitacao;
- hash do arquivo salvo.

### 7.9.2 Exemplo de log de coleta

```markdown
# Collection Log — CASE-OSINT-WEB-007

| Time (UTC) | Action | Source | Result | Evidence ID |
|---|---|---|---|---|
| 10:00 | curl robots.txt | exemplo.org | 200, 14 lines | EV-007-001 |
| 10:05 | curl -I homepage | www.exemplo.org | headers captured | EV-007-002 |
| 10:12 | public search query | search engine | 12 results reviewed | EV-007-003 |
| 10:20 | archive lookup | public archive | 1 snapshot | EV-007-004 |
```

### 7.9.3 Hash e integridade

```bash
# Example: hash all collected evidence files
cd "$CASE_DIR/evidence" || exit 1
sha256sum * > "$CASE_DIR/evidence/evidence.sha256"

# Later verification
sha256sum -c "$CASE_DIR/evidence/evidence.sha256"
```

Hash nao substitui contexto. Ele prova que o arquivo nao mudou desde o calculo; nao prova que a interpretacao esta correta.

### 7.9.4 Cadeia de custodia simplificada

```yaml
case_id: "CASE-OSINT-WEB-007"
evidence_ids:
  - "EV-007-001"
  - "EV-007-002"
collector: "analista responsavel"
reviewer: "lider do time"
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
retention_days: 30
deletion: "secure delete after report acceptance"
legal_hold: "if required by policy"
```

### 7.9.5 Decisoes duvidosas

Registre decisoes com a mesma seriedade dos achados.

```markdown
# Decision Log

## DEC-007-01 — Exclude anonymous forum claims
Date: 2026-12-18
Decision: Do not treat forum claims as evidence of ownership.
Reason: Low source reliability, no corroboration.
Impact: Finding kept as lead only, not included in executive summary.
```

---

## 7.10 Validacao: do achado ao fato

Validacao transforma observacao em afirmacao confiavel. Use o metodo do capitulo 1: origem, contexto e corroboracao.

### 7.10.1 Regra das tres perguntas

Para cada achado de superficie web:

1. **Origem**: qual fonte publica mostrou isso?
2. **Contexto**: em que data, configuracao e finalidade foi publicado?
3. **Corroboracao**: outra fonte independente confirma?

### 7.10.2 Corroboracao tipica

| Achado | Fonte 1 | Fonte 2 independente | Resultado |
|---|---|---|---|
| Subdominio publico | Resposta HTTP | Certificado publico | Confianca alta |
| Documento indexado | Busca publica | Link no site oficial | Confianca alta |
| Tecnologia declarada | Cabecalho | Biblioteca visivel no HTML | Confianca media |
| Versao antiga em cache | Arquivo historico | Nenhuma fonte atual | Confianca baixa |

### 7.10.3 Matriz de confianca aplicada

```yaml
finding: "public PDF contains corporate email in author field"
source_quality: "B"
corroboration:
  - "search result title"
  - "HTTP headers from official path"
freshness: "2026-12-18"
context: "document appears intended for external distribution"
confidence: "medium-high"
impact: "privacy hygiene; not a breach by itself"
recommendation: "mask field or republish clean copy"
```

### 7.10.4 Falsos positivos comuns

- Cabecalho de CDN interpretado como servidor final.
- Cache antigo interpretado como conteudo atual.
- Documento de terceiro com o mesmo nome da organizacao.
- Dominio parecido, mas nao pertencente ao escopo.
- Link quebrado interpretado como servico ativo.

### 7.10.5 Regra de ouro da validacao

```text
Se duas fontes independentes concordam e o contexto e coerente, aumente a confianca.
Se uma fonte contradiz a outra, reduza a confianca e escreva a contradicao.
Nunca promova confianca apenas porque a ferramenta repetiu o mesmo resultado.
```

---

## 7.11 Remediacao responsavel

O objetivo final de uma investigacao defensiva e reduzir risco, nao acumular achados.

### 7.11.1 Fluxo recomendado

```text
1. Validar o achado.
2. Classificar confianca e impacto.
3. Identificar o responsavel interno pelo ativo.
4. Encaminhar por canal privado e autorizado.
5. Acompanhar prazo definido pela politica.
6. Verificar a correcao com nova observacao minima.
7. Arquivar evidencias aplicando retencao.
```

### 7.11.2 Modelo de notificacao interna

```markdown
Subject: Public web exposure review — CASE-OSINT-WEB-007

Team: Web Assets

Summary:
One public PDF was observed with a corporate email in its metadata field.

Evidence:
EV-007-003 (headers captured; full file not retained).

Confidence:
Medium-high. Source is the official domain; no contradictory evidence found.

Recommended action:
Review the published copy and republish a cleaned version if appropriate.

Scope note:
No authentication, credential testing, exploitation, or interaction with third parties was performed.
```

### 7.11.3 Priorizacao

| Impacto | Urgencia | Prioridade | Exemplo |
|---|---|---|---|
| Alto | Alta | P1 | Documento publico com dados sensiveis reais |
| Alto | Baixa | P2 | Configuracao publica que merece revisao |
| Baixo | Alta | P3 | Link quebrado em pagina muito visitada |
| Baixo | Baixa | P4 | Tecnologia declarada sem contexto de risco |

### 7.11.4 Verificacao posterior

Depois da remediacao:

```text
[ ] Repetir apenas a observacao minima necessaria.
[ ] Registrar nova data e novo evidence ID.
[ ] Comparar com a evidencia anterior.
[ ] Marcar o achado como corrigido, parcial ou nao alterado.
[ ] Atualizar o relatorio com o resultado.
```

Nao use a verificacao posterior como desculpa para ampliar a coleta.

### 7.11.5 Divulgacao externa

Se o ativo nao pertencer a organizacao do analista:

- usar canal oficial de divulgacao responsavel;
- nao publicar detalhes exploraveis;
- nao exigir resposta imediata;
- respeitar politicas da plataforma;
- registrar a comunicacao com TLP apropriado.

---

## 7.12 Caso hipotetico autorizado

### 7.12.1 Cenario

A Empresa Exemplo solicitou uma revisao defensiva da superficie web publica de `exemplo.org`. O pedido foi aprovado pelo ticket `SEC-2026-207`. Nao ha autorizacao para testes ativos, autenticacao ou interacao com pessoas.

### 7.12.2 Declaracao de escopo

```text
Objetivo: identificar exposicoes publicas que possam contribuir para fraude ou confusao de clientes.
Escopo: dominio exemplo.org, paginas publicas, arquivos indexados e arquivo historico publico.
Fora de escopo: areas autenticadas, sistemas internos, credenciais, mensagens privadas, exploracao.
Entrega: tabela de achados, evidencias, confianca e recomendacoes de remediacao.
```

### 7.12.3 PIRs

```text
PIR-1 (Must): Which public paths are advertised in robots.txt and sitemap.xml?
PIR-2 (Must): Which HTTP headers are visible on the main public page?
PIR-3 (Must): Which document files are indexed under exemplo.org?
PIR-4 (Should): Which historical captures differ from the current public notice page?
PIR-5 (Must): Which findings are ready for remediation with sufficient evidence?
```

### 7.12.4 Plano de coleta

| PIR | Fonte | Metodo | Restricao | Parada |
|---|---|---|---|---|
| PIR-1 | robots.txt e sitemap | uma requisicao por arquivo | sem deriva de caminhos | arquivos lidos |
| PIR-2 | pagina principal | `curl -sSI` | sem payloads | cabecalhos salvos |
| PIR-3 | indice publico | consultas `site:` e `filetype:` | sem download em massa | 20 resultados revisados |
| PIR-4 | arquivo publico | uma consulta por URL | contexto historico explicito | 2 snapshots revisados |
| PIR-5 | evidencias | matriz de confianca | revisao por par | todos os achados classificados |

### 7.12.5 Execucao resumida

```bash
# Example: setup and limited collection
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-WEB-007"
mkdir -p "$CASE_DIR"/{notes,logs,evidence,reports}

printf '%s\n' 'Authorized defensive web surface review.' > "$CASE_DIR/notes/objective.md"
printf '%s\n' 'No authentication, no exploitation, no credential testing.' >> "$CASE_DIR/notes/scope.md"

curl -sS --max-time 10 -A "OSINT-Class-Exercise" https://exemplo.org/robots.txt \
  > "$CASE_DIR/evidence/EV-007-001-robots.txt"

curl -sSI --max-time 10 -A "OSINT-Class-Exercise" https://exemplo.org/ \
  > "$CASE_DIR/evidence/EV-007-002-headers.txt"

sha256sum "$CASE_DIR"/evidence/* > "$CASE_DIR/evidence/evidence.sha256"
```

### 7.12.6 Achados hipoteticos

| ID | Achado | Fonte | Confianca | Impacto |
|---|---|---|---|---|
| F-01 | robots.txt indica area temporaria | Arquivo publico | Alta | Revisar necessidade da area |
| F-02 | Cabecalho de servidor generico | HTTP publico | Media | Confirmar camada de proxy |
| F-03 | PDF publico com email corporativo em metadado | Indice publico | Media-alta | Higiene de privacidade |
| F-04 | Aviso antigo diferente da pagina atual | Arquivo historico | Media | Risco de confusao temporal |

### 7.12.7 Relatorio final resumido

```markdown
# Web Surface Review — exemplo.org

## Objective
Identify public web exposure for defensive remediation under ticket SEC-2026-207.

## Method
Public HTTP reads, public search index, public web archive. No authentication,
credential testing, exploitation, or interaction with people.

## Findings
1. Public robots.txt references a temporary upload path (confidence: high).
2. Server header is generic and likely proxied (confidence: medium).
3. One indexed PDF has a corporate email in metadata (confidence: medium-high).
4. Archived notice differs from current notice (confidence: medium).

## Recommendations
- Confirm ownership of the temporary path.
- Review header disclosure policy with the infrastructure team.
- Republish a cleaned copy of the document if appropriate.
- Label historical notices with publication dates.

## Handling
TLP: AMBER. Personal data masked. Evidence retained for 30 days.
```

### 7.12.8 Licoes do caso

- Um arquivo publico simples gerou uma acao concreta de remediacao.
- Nenhuma ferramenta agressiva foi necessaria.
- Confianca foi atribuida por achado, nao para o relatorio inteiro.
- O historico foi tratado como contexto, nao como situacao atual.
- Dados pessoais foram mascarados antes do compartilhamento.

---

## 7.13 Checklists operacionais

### 7.13.1 Antes da coleta

```text
[ ] PIRs escritos
[ ] Escopo e fora de escopo aprovados
[ ] Fontes permitidas listadas
[ ] Ambiente isolado conforme capitulo 3
[ ] Nome de usuario de requisicao definido
[ ] Politica de retencao definida
[ ] Regras de mascaramento definidas
```

### 7.13.2 Durante a coleta

```text
[ ] Uma requisicao por vez, com proposito claro
[ ] Timestamp registrado
[ ] Ferramenta e versao registradas
[ ] Evidencia salva com identificador
[ ] Parada imediata em caso de 429 ou sinal de impacto
[ ] Nenhum cookie usado para acesso
[ ] Nenhum payload enviado
```

### 7.13.3 Depois da coleta

```text
[ ] Hash calculado
[ ] Duplicatas removidas
[ ] Confianca atribuida por achado
[ ] Dados pessoais irrelevantes descartados
[ ] Relatorio revisado quanto a linguagem
[ ] Encaminhamento feito por canal autorizado
[ ] Plano de retencao aplicado
```

### 7.13.4 Checklist etico final

```text
[ ] Nao tentei autenticar.
[ ] Nao usei credenciais de terceiros.
[ ] Nao fiz brute force, credential stuffing ou bypass.
[ ] Nao explorei falha alguma.
[ ] Nao interagi com pessoas para obter dados.
[ ] Nao publiquei dados pessoais encontrados.
[ ] Registrei limites e incertezas no relatorio.
```

---

## 7.14 Erros comuns e limites eticos/legais

### 7.14.1 Erros tipicos

| Erro | Consequencia | Correcao |
|---|---|---|
| Coletar sem PIR | Volume sem valor | Escrever perguntas primeiro |
| Transformar `Disallow` em segredo | Interpretacao errada | Tratar como pista de configuracao |
| Repetir requisicoes em massa | Impacto e bloqueio | Limitar e parar |
| Guardar arquivos irrelevantes | Risco de privacidade | Baixar apenas o necessario |
| Publicar achado com dados pessoais | Dano a terceiros | Mascarar antes de compartilhar |
| Declarar vulnerabilidade sem prova | Falha de confianca | Usar linguagem de observacao |
| Explorar tecnologia identificada | Saida do escopo etico | Encaminhar ao responsavel |

### 7.14.2 Limites legais e contratuais

Mesmo informacao publica pode estar sujeita a:

- leis de protecao de dados pessoais;
- termos de servico de plataformas e mecanismos de busca;
- direitos autorais sobre documentos e imagens;
- regras contratuais de confidencialidade;
- normas setoriais de seguranca e privacidade;
- legislacao sobre acesso indevido e fraude computacional.

### 7.14.3 Modelo de recusa responsavel

```text
Pedido: "Ache os arquivos privados que estao no servidor e me mande o conteudo."

Resposta:
"Nao posso acessar areas privadas, usar credenciais ou burlar controles.
Posso revisar apenas o que esta publicamente disponivel e encaminhar
eventual exposicao ao responsavel pelo ativo."
```

### 7.14.4 Quando envolver juridico ou privacidade

- achado com dados sensiveis de pessoas;
- documento com informacao de crianca ou adolescente;
- conteudo possivelmente ilicito;
- exposicao em multiplas jurisdicoes;
- solicitacao de publicacao externa;
- pedido que envolva terceiro sem relacao com o escopo.

---

## 7.15 Resumo do capitulo

```text
[ ] Superficie web publica e observavel sem autenticacao ou burla.
[ ] robots.txt e sitemap sao pistas, nao autorizacao.
[ ] Headers ajudam a descrever configuracao, mas podem refletir proxies.
[ ] Tecnologias identificadas nao devem gatilhar exploracao.
[ ] Arquivos indexados exigem minimizacao e mascaramento.
[ ] Arquivos historicos exigem contexto temporal explicito.
[ ] Links quebrados fazem parte do inventario defensivo.
[ ] Evidencia rastreavel inclui fonte, metodo, data, hash e decisao.
[ ] Confianca depende de corroboracao independente.
[ ] Remediacao acontece por canal autorizado e com verificacao minima.
```

O proximo capitulo trata de redes sociais. A mesma disciplina se aplica: observar o que e publico, nao interagir com alvos, nao expor pessoas e registrar cada evidencia.

---

## Exercicios

1. Escreva um PIR sobre robots.txt e outro sobre arquivos indexados. Defina o criterio de parada de cada um.

2. Explique, em cinco linhas, por que `Disallow` nao significa "conteudo secreto".

3. Monte uma tabela com cinco cabecalhos HTTP e o que cada um permite afirmar com seguranca.

4. Classifique como observacao ou acao fora de escopo: ler `sitemap.xml`, testar senha em login, consultar cache de busca, enviar payload a parametro.

5. Crie um registro de evidencia para um cabecalho publico incluindo data, metodo, URL e hash.

6. Descreva como mascarar um email corporativo em tres versoes: relatorio executivo, anexo tecnico e log interno.

7. Elabore um fluxo de remediacao para um PDF indexado com metadado indesejado.

8. Compare uma pagina atual com uma captura arquivada hipotetica e escreva duas frases com niveis de confianca diferentes.

9. Escreva uma recusa responsavel para pedido de exploracao de falha descoberta durante footprinting.

10. Revise o caso do capitulo e aponte onde a sobrecoleta poderia ter ocorrido.

---

## Referencias

- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- OWASP Information Gathering and Threat Intelligence guidance.
- FIRST, Traffic Light Protocol (TLP).
- ENISA Threat Intelligence and data protection guidance.
- RFC 9309, Robots Exclusion Protocol.
- Sitemap protocol documentation published by major search providers.
- W3C Hypertext Transfer Protocol specifications.
- CA/Browser Forum Baseline Requirements for public certificates.
- LGPD — Lei 13.709/2018.
- GDPR — Regulation (EU) 2016/679.
- MITRE ATT&CK Reconnaissance tactics, para contexto defensivo.
- NIST SP 800-53, controls for information system inventory and configuration.
