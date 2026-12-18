---
layout: default
title: "05-busca-avancada-google-dorking"
---

# Capitulo 5 — Busca Avancada e Google Dorking

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Usar operadores de busca avancada para localizar informacoes publicas com precisao.
- Construir consultas defensivas para identificar exposicao acidental de ativos proprios.
- Diferenciar dorking etico (exposure assessment) de abuso ou acesso indevido.
- Reduzir ruido e falsos positivos com combinacao de operadores e validacao.
- Registrar consultas, resultados e evidencias de forma reproduzivel.
- Entender limites tecnicos: cache, indexacao, personalizacao e rate limits.
- Avaliar riscos legais e de privacidade ao encontrar dados sensiveis indexados.
- Definir um fluxo de resposta quando um dork revela exposicao real.

---

## 5.1 O que e busca avancada e o que e "dorking"

Busca avancada e o uso de operadores e filtros para refinar consultas em mecanismos de busca. "Google dorking" e o termo popular para consultas muito especificas que localizam paginas, arquivos ou padroes indexados.

Na pratica, dorking nao e uma tecnica de invasao. E uma tecnica de descoberta de conteudo indexado. O risco nao esta na busca em si, mas no que o analista faz depois de encontrar algo sensivel.

### 5.1.1 Uso legitimo vs uso abusivo

| Cenario | Intencao | Classificacao |
|---|---|---|
| Buscar documentos publicos da propria empresa com `site:` | Inventario e reducao de exposicao | Legitimo/defensivo |
| Localizar paginas de login publicas de ativos proprios | Exposure assessment autorizado | Legitimo/defensivo |
| Encontrar PDF indexado com metadados sensiveis da sua organizacao | Remediacao e saneamento | Legitimo/defensivo |
| Buscar paineis expostos de terceiros para tentar entrar | Preparacao para acesso indevido | Abusivo |
| Usar dorks para coletar dados pessoais e constranger alguem | Doxxing/assédio | Abusivo |
| Procurar arquivos de credenciais para reutilizar senhas | Abuso de credenciais | Abusivo |

### 5.1.2 Regra de ouro

```text
Se voce encontrou algo sensivel por busca, a acao correta e reportar e proteger.
Nao e explorar, baixar em excesso, compartilhar ou usar para obter acesso.
```

### 5.1.3 Por que isso importa para defesa

Organizacoes frequentemente expoem sem querer:

- documentos internos indexados;
- paginas de staging;
- listagens de diretorio;
- backups esquecidos;
- mensagens de erro detalhadas;
- paineis administrativos publicos;
- arquivos com metadados.

Buscas avancadas permitem que o defensor veja o que o atacante tambem consegue ver, mas com objetivo de correção.

---

## 5.2 Como os mecanismos de busca enxergam a web

Para usar operadores com eficiencia, e preciso entender o basico de indexacao.

### 5.2.1 Crawl, index, rank

```text
[Web publica] -> [Crawler coleta] -> [Indexa conteudo] -> [Consulta retorna resultados]
```

- **Crawl**: o robô visita URLs e segue links.
- **Index**: o conteúdo e processado e armazenado para busca.
- **Rank**: o mecanismo ordena resultados por relevancia e sinais diversos.

Consequencias para OSINT:

- nem tudo que existe esta indexado;
- nem tudo que esta indexado ainda existe;
- o resultado pode estar desatualizado;
- dois usuarios podem ver resultados diferentes.

### 5.2.2 O que pode influenciar resultados

| Fator | Efeito | Mitigacao |
|---|---|---|
| Localizacao | Resultados regionalizados | Registrar local/idioma/config |
| Historico de conta | Personalizacao | Usar navegador limpo/perfil dedicado |
| Idioma | Prioriza paginas no idioma | Testar `hl`/idioma quando aplicavel |
| Tempo | Páginas somem ou mudam | Registrar timestamp e capturar evidencia |
| Cache | Mostra versao antiga | Comparar com pagina ao vivo |
| Indexacao parcial | Conteudo incompleto | Validar manualmente |

### 5.2.3 Cache e versoes arquivadas

Cache pode ser util para confirmar que uma informacao esteve publica. Mas exige cautela:

- pode conter dados pessoais;
- pode estar desatualizado;
- nao deve ser usado para contornar remoção intencional com objetivo abusivo.

Em investigações defensivas, prefira registrar a evidencia minima necessaria e reportar ao responsavel.

### 5.2.4 robots.txt, noindex e realidade

`robots.txt` e diretivas como `noindex` influenciam indexacao, mas nao sao controles de acesso.

```text
robots.txt nao protege dado sensivel.
Controle de acesso protege dado sensivel.
```

Se um arquivo sensivel esta publico e indexado, o problema e a exposicao, nao o operador de busca.

---

## 5.3 Operadores essenciais

Os operadores variam levemente por mecanismo de busca. Os exemplos abaixo usam sintaxe comum, principalmente do Google. Sempre valide o comportamento atual na documentacao do provedor.

### 5.3.1 Tabela de operadores

| Operador | Funcao | Exemplo | Uso defensivo |
|---|---|---|---|
| `site:` | Limita ao dominio | `site:example.org` | Inventario de paginas indexadas |
| `filetype:` | Filtra tipo de arquivo | `site:example.org filetype:pdf` | Encontrar documentos publicos |
| `ext:` | Similar a filetype | `site:example.org ext:pdf` | Variante para arquivos |
| `intitle:` | Palavra no titulo | `intitle:"index of"` | Identificar listagens |
| `allintitle:` | Todas palavras no titulo | `allintitle:report 2026` | Filtro mais restrito |
| `inurl:` | Palavra na URL | `inurl:admin` | Localizar rotas publicas |
| `allinurl:` | Todas palavras na URL | `allinurl:admin login` | Refinar URLs |
| `intext:` | Palavra no corpo | `intext:"internal use only"` | Achar marcações em texto |
| `cache:` | Versao em cache (quando disponivel) | `cache:example.org` | Verificar historico recente |
| `"termo"` | Correspondencia exata | `"security policy"` | Reduzir ambiguidade |
| `-` | Excluir termo | `site:example.org -www` | Remover ruido |
| `OR` | Alternativa | `site:example.org (filetype:pdf OR filetype:docx)` | Ampliar tipos |
| `*` | Coringa | `"password * policy"` | Buscar variacoes |
| `()` | Agrupamento | `(inurl:login OR inurl:signin)` | Organizar logica |

Observacao: nem todo operador e garantido em todos os mecanismos ou contextos. Alguns (como `link:`) tiveram comportamento alterado ao longo do tempo.

### 5.3.2 Operador `site:`

Limita resultados a um dominio ou subdominio.

```text
site:example.org
site:docs.example.org
site:example.org "security contact"
```

Uso defensivo:

- ver paginas indexadas de um dominio proprio;
- identificar subdominios aparecendo em resultados;
- encontrar documentos publicos de um site especifico.

Armadilha:

- ausencia de resultado nao significa ausencia de exposicao;
- pode haver conteudo nao indexado ou bloqueado por robots.

### 5.3.3 Operador `filetype:`

Filtra por extensao/tipo.

```text
site:example.org filetype:pdf
site:example.org filetype:docx
site:example.org filetype:xlsx
site:example.org filetype:pptx
```

Uso defensivo:

- inventariar documentos publicos;
- revisar metadados e conteudo sensivel;
- localizar arquivos que deveriam estar em area autenticada.

Cuidado:

- baixar apenas o necessario;
- tratar arquivo como nao confiavel;
- nao abrir com macros habilitadas.

### 5.3.4 `intitle:` e `inurl:`

`intitle:` busca termos no titulo HTML. `inurl:` busca na URL.

```text
site:example.org intitle:"login"
site:example.org inurl:login
site:example.org inurl:admin
site:example.org intitle:"index of"
```

Uso defensivo:

- encontrar paginas de login expostas publicamente;
- localizar ambientes com nomenclatura de staging;
- detectar listagens de diretorio.

Cuidado:

- "login" no titulo nao significa vulnerabilidade;
- "admin" na URL nao autoriza teste de acesso.

### 5.3.5 Aspas, exclusao e agrupamento

Aspas buscam frase exata. O sinal `-` exclui termos.

```text
site:example.org "security policy"
site:example.org "incident response" -jobs
site:example.org (filetype:pdf OR filetype:docx) "public report"
```

Agrupamento ajuda a manter a logica clara:

```text
site:example.org (inurl:staging OR inurl:test OR inurl:dev) -"status page"
```

Essa consulta pode ser usada por uma equipe para encontrar ambientes de teste indexados do proprio dominio.

---

## 5.4 Montando dorks defensivos

Um dork defensivo responde a uma pergunta de exposicao. Ele deve ter objetivo, escopo e criterio de parada.

### 5.4.1 Modelo de construcao

```text
Objetivo + Escopo + Tipo de artefato + Sinal de exposicao - Ruido
```

Exemplo:

```text
Objetivo: encontrar documentos publicos potencialmente sensiveis
Escopo: site:example.org
Tipo: filetype:pdf OR filetype:docx
Sinal: "internal use only"
Ruido: -careers -press
```

Consulta:

```text
site:example.org (filetype:pdf OR filetype:docx) "internal use only" -careers -press
```

### 5.4.2 Biblioteca de dorks defensivos (autorizados)

As consultas abaixo sao exemplos para avaliacao de ativos proprios ou com autorizacao.

#### Inventario de documentos

```text
site:example.org (filetype:pdf OR filetype:docx OR filetype:xlsx OR filetype:pptx)
site:example.org filetype:pdf "policy"
site:example.org filetype:pdf "report"
```

#### Paginas de login publicas

```text
site:example.org (inurl:login OR inurl:signin OR intitle:"sign in")
site:example.org intitle:"admin" (inurl:login OR inurl:admin)
```

#### Ambientes nao produtivos

```text
site:example.org (inurl:staging OR inurl:test OR inurl:dev OR inurl:homolog)
site:*.example.org (inurl:staging OR inurl:test)
```

#### Listagens de diretorio

```text
site:example.org intitle:"index of"
site:example.org intitle:"index of" "parent directory"
```

#### Documentos com marcação de sensibilidade

```text
site:example.org (filetype:pdf OR filetype:docx) ("confidential" OR "internal use only" OR "restricted")
```

#### Exposicao de arquivos de configuracao (apenas inventario autorizado)

```text
site:example.org (ext:env OR ext:bak OR ext:old OR ext:log)
```

Importante: se um desses resultados apontar para arquivo sensivel, nao tente explorar. Registre evidencia minima e notifique o responsavel.

### 5.4.3 Dorks que NAO devem ser usados para abuso

Exemplos de padroes com alto risco de abuso (nao execute contra terceiros):

```text
# Do not use for unauthorized access or credential harvesting
site:third-party.example ext:env "DB_PASSWORD"
site:third-party.example "index of" "backup"
site:third-party.example inurl:admin "password"
```

Essas consultas podem localizar material sensivel. Em contexto nao autorizado, viram facilitacao de dano.

### 5.4.4 Adaptando para outros buscadores

O Bing, DuckDuckGo e outros mecanismos possuem operadores semelhantes, mas com diferencas. O principio e o mesmo:

- limitar escopo (`site:`);
- reduzir ruido (`-term`);
- buscar tipo/estrutura (`filetype:`, `inurl:`);
- registrar consulta e motor usado.

```text
Engine: Bing
Query: site:example.org (filetype:pdf OR filetype:docx) "security policy"
Collected at: 2026-12-18T10:00:00Z
```

---

## 5.5 Metodologia de exposure assessment com dorks

Dorking sem metodo vira curiosidade. Com metodo, vira controle de exposicao.

### 5.5.1 Fluxo recomendado

```text
1. Definir escopo autorizado
2. Listar tipos de exposicao a verificar
3. Criar consultas por categoria
4. Executar em lotes pequenos
5. Registrar resultados e falsos positivos
6. Validar manualmente paginas relevantes
7. Classificar risco e confidencialidade
8. Reportar para remediacao
9. Repetir apos correcoes
```

### 5.5.2 Matriz de consulta

| ID | Pergunta | Consulta | Resultado esperado | Acao |
|---|---|---|---|---|
| Q-001 | Ha PDFs publicos fora do esperado? | `site:example.org filetype:pdf` | Lista de PDFs | Revisar dono/necessidade |
| Q-002 | Existem paginas de login indexadas? | `site:example.org inurl:login` | Rotas de login | Confirmar se deveriam ser publicas |
| Q-003 | Ha ambientes de teste indexados? | `site:example.org inurl:staging` | Páginas staging | Solicitar bloqueio/noindex/auth |
| Q-004 | Ha documentos marcados como internos? | `site:example.org filetype:pdf "internal use only"` | Docs sensiveis | Abrir incidente |

### 5.5.3 Criterios de parada

Defina quando parar para evitar coleta excessiva:

- primeiras 50 ocorrencias revisadas por consulta;
- 3 paginas consecutivas sem resultado relevante;
- limite de tempo do caso;
- sinal de dado pessoal/sensivel fora do escopo.

### 5.5.4 Priorizacao

Nem todo achado tem mesmo peso.

| Achado | Probabilidade | Impacto | Prioridade |
|---|---|---|---|
| PDF institucional publico | Alta | Baixo | Baixa |
| Documento com metadado interno | Media | Medio | Media |
| Arquivo com credencial/secreto | Media | Alto | Critica |
| Backup exposto publicamente | Baixa/Media | Alto | Critica |
| Login administrativo publico | Alta | Medio | Alta (avaliar contexto) |

### 5.5.5 Validacao manual

Para cada resultado relevante, valide:

```text
[ ] A URL pertence ao escopo?
[ ] O conteudo ainda esta acessivel?
[ ] O resultado e atual ou cache antigo?
[ ] Existe dado pessoal/sensivel?
[ ] O achado responde ao PIR?
[ ] A evidencia foi capturada com timestamp?
[ ] Foi classificado o nivel de confianca?
```

---

## 5.6 Reducao de ruido e falsos positivos

O maior custo de dorking nao e achar resultados. E achar resultados irrelevantes.

### 5.6.1 Causas comuns de ruido

- termos genericos (`admin`, `login`, `test`);
- dominio com muito conteudo institucional;
- resultados de terceiros citando seu dominio;
- paginas de carreiras/documentacao legitimas;
- cache desatualizado;
- homonimos e nomes de produto comuns.

### 5.6.2 Tecnicas de refinamento

#### 1. Excluir termos conhecidos

```text
site:example.org inurl:login -support -docs -careers
```

#### 2. Restringir a subdominio

```text
site:app.example.org inurl:login
```

#### 3. Agrupar por tipo

```text
site:example.org (filetype:xlsx OR filetype:csv) "report"
```

#### 4. Usar frase exata

```text
site:example.org "internal use only"
```

#### 5. Combinar sinal forte + escopo forte

Consulta fraca:

```text
admin login
```

Consulta melhor:

```text
site:example.org (inurl:admin OR inurl:login) intitle:"sign in"
```

### 5.6.3 Classificando resultados

Use etiquetas simples:

| Etiqueta | Significado | Exemplo |
|---|---|---|
| Relevant | Dentro do escopo e util | PDF publico indevido |
| Irrelevant | Fora do objetivo | Pagina de carreiras |
| False positive | Parece exposicao, mas nao e | Doc com palavra "confidential" em template |
| Duplicate | Mesmo conteudo/URL | URL com parametros UTM |
| Sensitive | Contem dado sensivel | Metadado pessoal |

### 5.6.4 Exemplo de triagem

```markdown
| Query ID | URL | Tag | Notes | Evidence |
|---|---|---|---|---|
| Q-001 | https://example.org/report.pdf | Relevant | Public report, approved | EV-001 |
| Q-001 | https://example.org/jobs.pdf | Irrelevant | Careers content | - |
| Q-004 | https://example.org/template.pdf | False positive | "confidential" appears as sample text | EV-002 |
| Q-002 | https://app.example.org/login | Relevant | Public login page, expected | EV-003 |
```

### 5.6.5 Lidando com falsos positivos

Falso positivo nao e perda de tempo quando bem registrado. Ele melhora consultas futuras.

Registre:

- consulta usada;
- por que o resultado parecia relevante;
- por que foi descartado;
- como refinar a consulta.

```yaml
query_id: Q-004
query: 'site:example.org filetype:pdf "confidential"'
false_positive:
  url: "https://example.org/template.pdf"
  reason: "keyword appears in training template, no sensitive data"
  refinement: 'site:example.org filetype:pdf "confidential" -"sample template" -"training"'
```

---

## 5.7 Busca responsavel, limites e rate limits

Mecanismos de busca possuem termos de uso, controles antiabuso e limites automaticos. Mesmo em uma avaliacao defensiva, o analista deve agir com moderacao.

### 5.7.1 O que evitar

- automacao agressiva de consultas;
- scraping massivo de resultados;
- tentativas de burlar CAPTCHA ou bloqueios;
- criacao de contas falsas para contornar limites;
- distribuicao de consultas para esconder identidade com objetivo abusivo.

Essas praticas podem violar termos, leis ou politicas internas. Alem disso, nao sao necessarias para exposure assessment bem planejado.

### 5.7.2 Sinais de que voce esta exagerando

| Sinal | O que significa | Acao recomendada |
|---|---|---|
| CAPTCHA frequente | Controle antiabuso ativado | Reduzir ritmo, parar lote |
| HTTP 429 | Rate limit | Esperar, revisar volume |
| Respostas inconsistentes | Bloqueio/variacao de backend | Registrar e nao insistir |
| Muitas consultas sem PIR | Deriva de escopo | Voltar ao plano |
| Download de muitos arquivos | Sobrecoleta | Limitar ao necessario |

### 5.7.3 Ritmo defensivo

Uma abordagem profissional:

```text
- lote pequeno de consultas (ex.: 5-10 por categoria)
- revisao manual dos resultados
- registro imediato
- pausa entre lotes
- aprofundar apenas achados relevantes
```

### 5.7.4 Politica de consulta

```yaml
search_policy:
  case_id: CASE-2026-020
  authorized_scope: "example.org"
  engines:
    - name: "Google"
      purpose: "public index discovery"
    - name: "Bing"
      purpose: "result comparison"
  max_queries_per_batch: 10
  max_results_reviewed_per_query: 30
  max_file_downloads: 10
  stop_on_sensitive_data: true
  log_required: true
```

### 5.7.5 Registro de consulta

Cada consulta relevante deve ser registrada.

```markdown
## Query Log

| Time (UTC) | Engine | Query | Purpose | Top Result Reviewed | Notes |
|---|---|---|---|---|---|
| 2026-12-18T10:00:00Z | Google | site:example.org filetype:pdf | Inventory public PDFs | 20 | 2 relevant |
| 2026-12-18T10:10:00Z | Google | site:example.org inurl:login | Find public login pages | 15 | 1 expected |
```

### 5.7.6 Quando usar API oficial

Se a organizacao precisa de monitoramento recorrente e o provedor oferece API oficial, prefira API com termos claros, autenticação autorizada e limites documentados.

Beneficios:

- previsibilidade;
- conformidade;
- logs melhores;
- menor risco de bloqueio.

Se nao houver API adequada, mantenha coleta manual, pequena e documentada.

---

## 5.8 Evidencias e documentacao de buscas

Uma busca sem registro nao e reproduzivel. Em OSINT defensivo, a evidencia da descoberta e tao importante quanto a descoberta.

### 5.8.1 O que registrar em cada consulta

| Campo | Exemplo | Por que importa |
|---|---|---|
| query_id | Q-017 | Rastreabilidade |
| timestamp_utc | 2026-12-18T10:10:00Z | Linha do tempo |
| analyst | analyst-name | Responsabilidade |
| engine | Google | Fonte pode mudar por motor |
| query | `site:example.org filetype:pdf` | Reproducao |
| scope_ticket | SEC-2026-100 | Autorizacao |
| purpose | Inventory public PDFs | Vinculo com PIR |
| results_reviewed | 20 | Limite de coleta |
| relevant_findings | 2 | Resultado |
| evidence_ids | EV-010, EV-011 | Ligacao com artefatos |
| notes | 1 false positive | Contexto |

### 5.8.2 Template de log em Markdown

```markdown
# Search Query Log

## Q-017
- Timestamp (UTC): 2026-12-18T10:10:00Z
- Analyst: analyst-name
- Engine: Google
- Profile: osint-base (clean)
- Query: site:example.org (filetype:pdf OR filetype:docx) "internal use only"
- Purpose: Detect publicly indexed documents marked internal
- Scope: example.org (authorized)
- Results reviewed: 30
- Relevant: 1
- False positives: 2
- Evidence:
  - EV-010 screenshot
  - EV-011 copied URL and metadata note
- Risk notes: document appears public; no download beyond necessary metadata check
```

### 5.8.3 Template em JSON

```json
{
  "query_id": "Q-017",
  "case_id": "CASE-2026-020",
  "timestamp_utc": "2026-12-18T10:10:00Z",
  "engine": "Google",
  "query": "site:example.org (filetype:pdf OR filetype:docx) \"internal use only\"",
  "purpose": "Detect publicly indexed documents marked internal",
  "scope": ["example.org"],
  "results_reviewed": 30,
  "relevant_count": 1,
  "false_positive_count": 2,
  "evidence_ids": ["EV-010", "EV-011"],
  "analyst": "analyst-name"
}
```

### 5.8.4 Captura de evidencia de resultado

Para um resultado relevante, capture o minimo necessario:

- URL exibida no resultado;
- URL final ao abrir;
- titulo da pagina;
- data/hora;
- screenshot da pagina publica;
- hash do arquivo capturado.

Evite capturar sua tela inteira se houver abas pessoais, notificacoes ou outros casos.

### 5.8.5 Evidencia de ausencia

Tambem registre buscas sem resultado. Isso ajuda a mostrar cobertura.

```text
Q-030 | 2026-12-18T11:00:00Z | site:example.org ext:sql | no relevant results in first 20 items
```

Ausencia de resultado nao prova ausencia de exposicao. Prova apenas que aquela consulta, naquele momento, nao retornou achados visiveis.

### 5.8.6 Preservacao de contexto

Quando um resultado some depois, seu registro pode ser a unica referencia. Por isso o log deve incluir:

- consulta exata;
- data/hora;
- trecho observado (minimo necessario);
- motivo de relevancia.

Se houver necessidade de preservar conteudo, use metodos aprovados pela politica da organizacao e respeite privacidade.

---

## 5.9 Riscos legais, privacidade e resposta a achados

Encontrar dado exposto nao concede direito de uso ilimitado.

### 5.9.1 Riscos comuns

| Risco | Situacao | Mitigacao |
|---|---|---|
| Privacidade | Documento indexado contem PII | Minimizar, mascarar, restringir acesso |
| Violacao de termos | Scraping automatizado agressivo | Coleta manual moderada ou API oficial |
| Dano a terceiros | Divulgação publica de dados sensiveis | Reporte responsavel |
| Contaminacao juridica | Acesso a area que exige autenticacao | Nao prosseguir, registrar e escalar |
| Overcollection | Baixar tudo "por seguranca" | Limitar ao PIR |

### 5.9.2 Se voce encontrar dados sensiveis

Fluxo defensivo:

```text
1. Pare a coleta excessiva.
2. Registre URL, horario e contexto minimo.
3. Nao compartilhe publicamente.
4. Nao use credenciais ou dados pessoais encontrados.
5. Mascarar dados no relatorio.
6. Notificar o dono/CSIRT/compliance conforme politica.
7. Recomendar remediacao (remover, restringir, rotacionar, revisar indexacao).
```

### 5.9.3 Mascaramento em relatorio

Exemplo:

```text
Encontrado: nome completo + email pessoal em PDF publico.
Relatorio: "PDF publico contem identificador pessoal (nome) e contato pessoal mascarado (j***@e***.com)."
```

Nao copie o dado completo se ele nao for necessario para a tomada de decisao.

### 5.9.4 Quando envolver juridico/compliance

Envolva juridico/compliance quando:

- ha grande volume de PII;
- dados de menores;
- dados de saude/financeiros;
- exposicao de clientes;
- risco de notificacao regulatoria;
- solicitacao de compartilhamento externo.

### 5.9.5 Comunicação segura do achado

Modelo de mensagem interna:

```markdown
Subject: Public exposure identified via authorized search assessment

- Case: CASE-2026-020
- Scope: example.org (authorized)
- Finding: Publicly indexed document appears to contain internal metadata
- Evidence: EV-010, EV-011 (stored in restricted case folder)
- Risk: Medium
- Recommended action: Remove document or restrict access, sanitize metadata, review indexing
- Notes: No authentication bypass or exploitation performed
```

---

## 5.10 Casos hipoteticos autorizados

### Caso A — Documento interno indexado

**Contexto:** a equipe de seguranca da ExampleOrg recebeu autorizacao para revisar exposicao publica em `example.org`.

Consulta:

```text
site:example.org (filetype:pdf OR filetype:docx) ("internal use only" OR "confidential")
```

Resultado hipotetico:

- 3 documentos retornados;
- 2 eram templates publicos sem dados sensiveis;
- 1 continha tabela com emails corporativos internos.

Acao correta:

- registrar Q-ID e URL;
- baixar apenas o arquivo relevante para evidencia controlada;
- gerar hash;
- mascarar emails no relatorio;
- recomendar remoção/restricao e sanitizacao.

Acao incorreta:

- publicar o link em rede social para "alertar";
- enviar o arquivo para fora sem necessidade;
- usar os emails para testes de phishing.

### Caso B — Pagina de staging indexada

Consulta:

```text
site:example.org (inurl:staging OR inurl:test OR inurl:homolog)
```

Resultado hipotetico:

- aparece `https://staging.example.org/login`.

Acao correta:

- confirmar que o host esta no escopo;
- capturar screenshot e headers;
- verificar se e pagina publica esperada;
- abrir ticket para o time de plataforma.

Acao incorreta:

- testar credenciais;
- rodar scanner invasivo;
- tentar bypass de login.

### Caso C — Listagem de diretorio

Consulta:

```text
site:example.org intitle:"index of"
```

Resultado hipotetico:

- pagina de indice com arquivos publicos de imagens.

Acao correta:

- avaliar se a listagem era intencional;
- verificar se ha arquivos sensiveis misturados;
- recomendar desabilitar indexacao de diretorio se nao houver necessidade.

### Caso D — Falso positivo de "admin"

Consulta:

```text
site:example.org inurl:admin
```

Resultado hipotetico:

- URL `/blog/admin-tips`.

Analise:

- a palavra "admin" aparece no slug do blog;
- nao ha painel administrativo;
- nao ha evidencia de exposicao.

Registro:

```text
Tag: false positive
Reason: keyword matched editorial URL, no administrative interface
```

Esse registro evita repetir o mesmo erro em ciclos futuros.

### Caso E — Documento com metadado

Consulta:

```text
site:example.org filetype:pdf "project plan"
```

Resultado hipotetico:

- PDF publico legitimo, mas metadados mostram software interno e nome de usuario.

Acao defensiva:

- documentar com mascaramento;
- recomendar sanitizacao de metadados no pipeline de publicacao;
- manter evidencia em pasta restrita.

---

## 5.11 Automacao leve e segura para registrar consultas

Automacao em busca web deve ser usada com extremo cuidado. Em geral, para Google dorking manual, a melhor "automacao" e um log estruturado.

### 5.11.1 Gerador de plano de consultas

O script abaixo nao faz scraping. Ele apenas cria um plano de consultas para execucao manual controlada.

```python
# Safe example: generate a manual query plan (no web scraping)
import csv
from datetime import datetime, timezone

queries = [
    ("Q-001", "site:example.org filetype:pdf", "Inventory public PDFs"),
    ("Q-002", "site:example.org (inurl:login OR inurl:signin)", "Find public login pages"),
    ("Q-003", "site:example.org (inurl:staging OR inurl:test)", "Find non-prod pages"),
    ("Q-004", "site:example.org filetype:pdf \"internal use only\"", "Find sensitive markings"),
]

out = "query-plan.csv"
with open(out, "w", newline="", encoding="utf-8") as fh:
    writer = csv.writer(fh)
    writer.writerow(["query_id", "created_at_utc", "query", "purpose", "status"])
    for qid, query, purpose in queries:
        writer.writerow([qid, datetime.now(timezone.utc).isoformat(), query, purpose, "pending"])

print(f"created {out}")
```

### 5.11.2 Log de resultados em JSON Lines

```python
# Safe example: append manual review results
import json
from datetime import datetime, timezone

entry = {
    "query_id": "Q-001",
    "timestamp_utc": datetime.now(timezone.utc).isoformat(),
    "engine": "Google",
    "query": "site:example.org filetype:pdf",
    "reviewed": 20,
    "relevant": 2,
    "false_positives": 3,
    "notes": "No sensitive personal data retained",
}

with open("search-log.ndjson", "a", encoding="utf-8") as fh:
    fh.write(json.dumps(entry, ensure_ascii=False) + "\n")
```

### 5.11.3 Checklist para scripts relacionados a busca

```text
[ ] O script respeita escopo autorizado?
[ ] Existe limite de consultas/itens?
[ ] Existe timeout e tratamento de erro?
[ ] Existe log?
[ ] O script evita burlar CAPTCHA/controles?
[ ] O script evita baixar conteudo desnecessario?
[ ] Ha pausa/backoff quando aplicavel?
[ ] A saida evita armazenar PII sem necessidade?
```

### 5.11.4 O que nao automatizar

Nao automatize:

- bypass de mecanismos antiabuso;
- login com credenciais de terceiros;
- coleta massiva de resultados de busca;
- download em massa de arquivos sensiveis;
- correlacao que exponha pessoas sem necessidade.

---

## 5.12 Tabelas de consulta para exposure assessment

### 5.12.1 Por tipo de ativo

| Ativo | Objetivo | Consulta exemplo | Evidencia |
|---|---|---|---|
| Site institucional | Inventariar paginas | `site:example.org` | URLs e screenshots |
| Documentos | Encontrar PDFs/DOCX | `site:example.org filetype:pdf` | Lista + hashes |
| Login pages | Confirmar exposicao esperada | `site:example.org inurl:login` | URL + headers |
| Staging | Achar ambientes nao-prod | `site:example.org inurl:staging` | URL + dono |
| Diretórios | Detectar index of | `site:example.org intitle:"index of"` | Screenshot |

### 5.12.2 Por risco

| Risco | Sinal | Exemplo de consulta | Resposta |
|---|---|---|---|
| Baixo | Documento publico esperado | `site:example.org filetype:pdf "annual report"` | Validar e registrar |
| Medio | Metadado interno | `site:example.org filetype:docx` | Revisar metadados |
| Alto | Marcação interna | `site:example.org filetype:pdf "internal use only"` | Remover/restringir |
| Critico | Segredo/backup | `site:example.org (ext:bak OR ext:env)` | Incidente imediato |

### 5.12.3 Por ruido esperado

| Problema | Exemplo | Ajuste |
|---|---|---|
| Muitos resultados de blog | `site:example.org admin` | `site:example.org inurl:admin -blog` |
| Documentos de carreira | `site:example.org filetype:pdf` | adicionar `-careers -jobs` |
| Termo ambiguo | `site:example.org test` | usar `inurl:test OR inurl:staging` |
| Resultado antigo | cache desatualizado | validar URL ao vivo |

---

## 5.13 Checklist rapido de dorking defensivo

### Antes

```text
[ ] Tenho autorizacao/escopo para o dominio?
[ ] Defini PIRs e categorias de exposicao
[ ] Preparei log de consultas
[ ] Defini limite de resultados por consulta
[ ] Sei como tratar dado sensivel
```

### Durante

```text
[ ] Usei consultas pequenas e focadas
[ ] Registrei engine, hora e query
[ ] Validei URL final
[ ] Classifiquei falso positivo
[ ] Evitei downloads desnecessarios
[ ] Parei ao encontrar dado sensivel fora do esperado
```

### Depois

```text
[ ] Gerei hashes dos artefatos
[ ] Mascararei PII no relatorio
[ ] Classifiquei risco e confianca
[ ] Registrei recomendacao de remediacao
[ ] Defini retencao dos dados
```

---

## 5.14 Exercicios

### Exercicio 1 — Construir consultas

Para o dominio autorizado `example.org`, crie 5 consultas:

1. inventario de PDFs;
2. paginas de login;
3. ambientes de staging;
4. documentos com "internal use only";
5. listagens de diretorio.

### Exercicio 2 — Refinar ruido

A consulta `site:example.org admin` retornou paginas de blog. Reescreva a consulta para reduzir ruido.

### Exercicio 3 — Plano de triagem

Monte uma tabela com colunas: query_id, query, purpose, reviewed, relevant, false_positive, evidence.

### Exercicio 4 — Resposta a achado

Um PDF publico contem email pessoal de terceiro. Escreva o fluxo de resposta em 6 passos.

### Exercicio 5 — Classificacao

Classifique cada item como uso legitimo ou abusivo:

- revisar PDFs publicos do proprio site;
- procurar backups de terceiros para baixar credenciais;
- identificar pagina de staging da propria empresa;
- usar resultado de busca para contornar login.

### Exercicio 6 — Registro de ausencia

Explique por que "nenhum resultado" nao significa "nenhuma exposicao".

---

## 5.15 Referencias

- Google Search Help — Advanced Search operators (documentacao de operadores suportados): https://support.google.com/websearch/answer/2466433
- Google Search Central — Como a Busca funciona: https://developers.google.com/search/docs/fundamentals/how-search-works
- Google Search Central — robots.txt e controle de rastreamento: https://developers.google.com/search/docs/crawling-indexing/robots/intro
- RFC 9309 — Robots Exclusion Protocol: https://www.rfc-editor.org/rfc/rfc9309
- OWASP Web Security Testing Guide — Information Gathering: https://owasp.org/www-project-web-security-testing-guide/
- CISA — Reducing the Attack Surface (orientacoes de exposicao/defesa): https://www.cisa.gov/

### Leituras relacionadas neste repositorio

- `docs/osint-manual/02-metodologia-planejamento.md`
- `docs/osint-manual/04-laboratorio-ferramentas-base.md`
- `docs/osint-manual/09-metadados-documentos.md`

### Nota final

Google dorking e uma habilidade de observacao. Em seguranca defensiva, o valor esta em encontrar exposicoes antes que virem incidente, documentar com rigor e ajudar a corrigir. A mesma consulta pode servir para defesa ou abuso; a diferenca esta na autorizacao, no objetivo e no que voce faz com o resultado.
