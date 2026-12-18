---
layout: default
title: "11-documentos-metadados-leaks"
---

# Capitulo 11 — Documentos, Metadados e Vazamentos

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Explicar como metadados de PDF e Office podem revelar informacao nao intencional.
- Usar exiftool, qpdf e strings de forma segura em copias de trabalho isoladas.
- Identificar conteudo oculto comum em documentos compartilhados.
- Encontrar exposicoes acidentais em fontes publicas sem acessar sistemas restritos.
- Sanitizar documentos proprios antes de publica-los e verificar o resultado.
- Reconhecer os limites da leitura de metadados e evitar conclusoes excessivas.
- Estruturar uma resposta inicial a vazamento com foco em revogar, rotacionar e reportar.
- Aplicar principios de LGPD e GDPR a dados pessoais presentes em documentos.
- Manter cadeia de custodia para documentos coletados e para copias sanitizadas.
- Produzir um relatorio defensivo que nao amplifique o dano do vazamento.

---

## 11.1 Contexto e importancia

Documentos publicos parecem "conteudo". Na pratica, sao containers. Um PDF ou arquivo Office pode carregar autor, maquina de origem, caminhos internos, versoes de software, datas, comentarios, historico de edicao e dados de terceiros.

Na maioria dos casos, nao houve ataque sofisticado. Houve um arquivo publicado sem revisao. OSINT defensivo encontra essas exposicoes antes que elas sejam usadas de forma prejudicial.

### 11.1.1 O que conta como documento publico

```text
Exemplos:
- PDF institucional em site publico;
- apresentacao divulgada em evento aberto;
- planilha publicada em portal de transparencia;
- formulario ou modelo disponivel para download;
- anexo em pagina publica;
- arquivo citado em comunicado oficial.

Nao e documento publico para fins deste capitulo:
- arquivo obtido por acesso nao autorizado;
- anexo de mensagem privada sem consentimento;
- dump obtido por compra, extorsao ou exploracao;
- arquivo em area que exige credencial que voce nao possui.
```

### 11.1.2 Como um metadado vira risco

```text
Autor do documento -> nome de usuario interno
Caminho de arquivo -> estrutura de diretorio/servidor
Software e versao -> tecnologia usada internamente
Data de criacao -> contexto de projeto
Email em cabecalho -> alvo de engenharia social
Comentarios -> informacao que nao deveria ter sido divulgada
```

Importante: descrever o risco e util para defesa. Usar essas pistas para atacar pessoa ou sistema nao e OSINT etico. O encaminhamento correto e sanitizar, corrigir e notificar o responsavel.

### 11.1.3 Tipos de documento e risco tipico

| Tipo | Metadados comuns | Risco tipico | Acao defensiva |
|---|---|---|---|
| PDF | Author, Creator, Producer, dates | Nome interno e ferramenta | Remover campos e verificar |
| DOCX | core.xml, app.xml, comentarios | Historico e revisoes | Inspecionar e limpar |
| XLSX | Planilhas ocultas, nomes definidos | Dados nao visiveis | Revisar planilhas e formulas |
| PPTX | Autor, notas do palestrante | Texto nao exibido | Revisar notas |
| CSV/JSON | Cabecalhos e valores | Dados pessoais em colunas | Filtrar e mascarar |
| EML/MSG | Cabecalhos de email | Enderecos e rotas internas | Minimizar e anonimizar |

---

## 11.2 Metadados em PDF

PDF e um formato de troca, mas pode guardar metadados em dicionarios, XMP e informacoes de ferramentas que o geraram.

### 11.2.1 Campos comuns

| Campo | Exemplo | Interpretacao segura |
|---|---|---|
| `Author` | Nome de pessoa ou setor | Indicio de autoria de edicao, nao prova de responsabilidade |
| `Creator` | Aplicativo que criou o documento | Pista de ferramenta usada |
| `Producer` | Conversor/gerador final | Pista de pipeline de publicacao |
| `CreateDate` | Data de criacao | Pode refletir geracao automatica |
| `ModDate` | Ultima modificacao | Pode ser data de exportacao |
| `Title` | Titulo do arquivo | Pode conter codigo interno |
| `Subject` | Assunto | Pode conter termos sensiveis |
| `Keywords` | Lista de palavras | Pode revelar projeto interno |
| `Pages` | Numero de paginas | Contexto basico |

### 11.2.2 Leitura com exiftool e pdfinfo

```bash
# Example: read document metadata groups without opening the PDF in a viewer
exiftool -a -u -g1 EV-2026-0201.pdf
```

```bash
# Example: show only common document fields
exiftool -Author -Creator -Producer -CreateDate -ModDate -Title -Subject \
  EV-2026-0201.pdf
```

```bash
# Example: export selected metadata as JSON for the case log
exiftool -j -Author -Creator -Producer -CreateDate -ModDate \
  EV-2026-0201.pdf > ../exports/EV-2026-0201-metadata.json
```

```bash
# Example: read basic PDF page and encryption information
pdfinfo EV-2026-0201.pdf
```

Se um PDF estiver criptografado, nao tente quebrar a senha. Solicite ao responsavel uma copia autorizada ou trabalhe apenas com o que e publico.

### 11.2.3 XMP e campos menos visiveis

XMP e um padrao de metadados embedado. Pode duplicar informacoes que aparecem em outras partes do arquivo.

```bash
# Example: list XMP tags when present
exiftool -XMP:all EV-2026-0201.pdf
```

```bash
# Example: search extracted text for internal-looking markers
strings -n 8 EV-2026-0201.pdf | head -n 60
```

`strings` encontra sequencias de caracteres, nao significado. Resultados podem vir de fontes embedadas, links, nomes de campos ou dados binarios interpretados como texto. Trate cada resultado como pista a ser confirmada.

### 11.2.4 Inspecao estrutural com qpdf

qpdf permite transformacoes estruturais que preservam conteudo. O modo QDF deixa o arquivo legivel em editor de texto para fins de analise.

```bash
# Example: create a QDF copy for structural inspection (never modify the original)
qpdf --qdf --object-streams=disable EV-2026-0201.pdf /tmp/EV-2026-0201-qdf.pdf
```

```bash
# Example: show the trailer dictionary
qpdf --show-object=trailer EV-2026-0201.pdf
```

```bash
# Example: check the file structure without changing it
qpdf --check EV-2026-0201.pdf
```

O arquivo QDF e uma copia de analise. Ele nao deve ser publicado: pode conter o mesmo conteudo sensivel do original, agora mais legivel.

### 11.2.5 Exemplo seguro e inseguro

```bash
# Safe example: metadata inspection in an isolated VM
exiftool -a -u -g1 EV-2026-0201.pdf
```

```bash
# Unsafe example: opening an unknown PDF on a personal workstation
xdg-open EV-2026-0201.pdf
```

PDFs podem conter formularios, links e recursos externos. Ambiente isolado e desativacao de recursos automaticos reduzem risco.

---

## 11.3 Metadados em documentos Office

Arquivos DOCX, XLSX e PPTX sao pacotes ZIP com varios componentes internos. Isso facilita a inspeção, mas tambem significa que conteudo "invisivel" pode viajar junto.

### 11.3.1 Estrutura basica de um OOXML

```text
file.docx
├── [Content_Types].xml
├── docProps/
│   ├── core.xml        (autor, datas, titulo)
│   ├── app.xml         (aplicativo, contadores, modelo)
│   └── custom.xml      (campos personalizados, quando existem)
├── word/
│   ├── document.xml    (texto principal)
│   ├── comments.xml    (comentarios)
│   └── settings.xml    (configuracoes, revisoes)
└── _rels/              (relacoes entre partes)
```

### 11.3.2 Leitura segura

```bash
# Example: list internal parts of an Office file
unzip -l EV-2026-0202.docx
```

```bash
# Example: read core properties without opening the document
unzip -p EV-2026-0202.docx docProps/core.xml
```

```bash
# Example: read application properties
unzip -p EV-2026-0202.docx docProps/app.xml
```

```bash
# Example: inspect metadata with exiftool
exiftool -a -u -g1 EV-2026-0202.docx
```

### 11.3.3 Conteudo oculto comum

| Artefato | Onde aparece | Risco |
|---|---|---|
| Comentarios | `word/comments.xml` | Texto nao exibido na pagina |
| Alteracoes rastreadas | `word/document.xml` | Versoes anteriores de frases |
| Notas do palestrante | `ppt/notesSlides/` | Texto reservado ao apresentador |
| Planilhas ocultas | `xl/workbook.xml` | Abas nao visiveis |
| Nomes definidos | `xl/workbook.xml` | Intervalos e referencias internas |
| Cabecalhos/rodapes | `word/header*.xml` | Texto repetido que passa despercebido |
| Campos personalizados | `docProps/custom.xml` | Identificadores internos |
| Historico de revisao | Configuracoes do aplicativo | Nomes de editores anteriores |

```bash
# Example: check whether a DOCX contains comments
unzip -l EV-2026-0202.docx | grep -i 'comments\|footnotes\|endnotes' || true
```

```bash
# Example: check for hidden sheet states in an XLSX
unzip -p EV-2026-0203.xlsx xl/workbook.xml | tr '>' '>\n' | grep -i 'state="hidden"\|state="veryHidden"' || true
```

A presenca de um componente interno nao prova que ha dado sensivel. Ela indica onde olhar com atencao.

### 11.3.4 Interpretacao cautelosa

```text
Exemplo hipotetico:
core.xml contem "lastModifiedBy: Equipe Comercial".

Conclusao correta: o documento registra que um usuario com esse nome participou
da edicao, segundo o aplicativo.

Conclusao incorreta: "fulano vazou o documento".
```

Autoria de metadado e uma pista tecnica, nao atribuicao de responsabilidade.

---

## 11.4 exiftool, strings e parsing basico

### 11.4.1 Papel de cada ferramenta

| Ferramenta | O que faz | O que nao faz |
|---|---|---|
| exiftool | Le/escreve metadados estruturados | Nao entende intencao do conteudo |
| pdfinfo | Resume propriedades basicas de PDF | Nao lista todos os metadados |
| qpdf | Inspeciona/transforma estrutura PDF | Nao sanitiza semanticamente o texto |
| strings | Extrai sequencias imprimiveis | Nao valida contexto |
| unzip | Lista/extrai partes de pacotes | Nao interpreta significado |
| jq | Processa saida JSON | Nao corrige dado de entrada |

### 11.4.2 Padronizando saida

```bash
# Example: normalize metadata to JSON for comparison across files
for f in EV-2026-0201.pdf EV-2026-0202.docx EV-2026-0203.xlsx; do
  exiftool -j -Author -Creator -Producer -CreateDate -ModDate "$f"
done > ../exports/metadata-batch.json
```

```bash
# Example: extract a specific field with jq
jq -r '.[0].Author // "not-present"' ../exports/metadata-batch.json
```

### 11.4.3 Cuidados com arquivos desconhecidos

```text
Checklist antes de processar:
[ ] Arquivo esta em VM isolada?
[ ] Copia de trabalho separada do original?
[ ] Hash calculado?
[ ] Macros desabilitadas?
[ ] Nenhum binario sera executado?
[ ] Ferramentas tem versao registrada?
```

```bash
# Example: record tool versions once per case
{
  echo "exiftool: $(exiftool -ver)"
  echo "qpdf: $(qpdf --version | head -n 1)"
  echo "date: $(date -Iseconds)"
} > ../logs/tool-versions.txt
```

---

## 11.5 Indexacao publica e exposicao acidental

Exposicao acidental costuma aparecer em busca publica, armazenamento mal configurado e links esquecidos. O trabalho defensivo e localizar, avaliar e encaminhar para correcao.

### 11.5.1 Buscas no proprio dominio

```text
Padroes conceituais (usar apenas em dominios proprios ou autorizados):
- site:exemplo.org filetype:pdf
- site:exemplo.org filetype:xlsx
- site:exemplo.org "confidencial"
- site:exemplo.org "interno"
- site:exemplo.org "uso interno"
- inurl:exemplo.org/uploads filetype:pdf
```

Essas buscas sao consultas publicas. Mesmo assim, limite volume, respeite termos do provedor e nao abra resultados fora do escopo.

### 11.5.2 Causas comuns

| Causa | Sinal tipico | Correcao |
|---|---|---|
| Permissao de bucket/objeto | Arquivo publico por URL direta | Ajustar politica e revisar logs |
| Listagem de diretorio | Indice com nomes de arquivos | Desabilitar listagem |
| PDF em area publica | Link indexado | Remover ou restringir |
| Backup esquecido | Arquivo com nome antigo | Remover e revisar pipeline |
| Compartilhamento externo | Link publico gerado por ferramenta | Revogar link e revisar politica |
| Documento de terceiro | Anexo em pagina parceira | Solicitar remocao ao responsavel |

### 11.5.3 Fronteira etica da descoberta

```text
Permitido:
- consultar indice publico;
- abrir pagina publica;
- registrar URL e timestamp;
- notificar o responsavel.

Nao permitido:
- usar credencial vazada para abrir arquivo;
- explorar configuracao para listar mais arquivos do que o publico;
- baixar integralmente dump com dados pessoais;
- republicar conteudo exposto;
- contatar pessoas cujos dados aparecem no arquivo sem base legal.
```

Se um link exige login que voce nao tem, pare. Acesso restrito nao e fonte aberta.

### 11.5.4 Matriz de triagem

| Achado | Severidade inicial | Acao imediata |
|---|---|---|
| PDF publico com autor interno | Baixa/media | Sanitizar e substituir |
| Planilha publica com emails corporativos | Media | Remover e avaliar notificacao |
| Documento com dados pessoais de terceiros | Alta | Isolar, notificar DPO/juridico |
| Arquivo com segredo tecnico | Alta | Revogar/rotacionar e abrir incidente |
| Link publico com acesso a area interna | Alta | Revogar link e investigar configuracao |

Severidade inicial e provisoria. Confirmacao e contexto podem aumentar ou reduzir o nivel.

### 11.5.5 Registro de uma busca defensiva

Toda busca em dominio proprio deve virar evidencia rastreavel. Isso vale mesmo quando o resultado e "nada encontrado".

```yaml
evidence_id: "EV-2026-0204"
case_id: "CASE-2026-OSINT-020"
collected_at: "2026-12-18T11:00:00Z"
source_type: "public-search-index"
query: "site:example.org filetype:pdf \"internal use\""
engine: "public search provider"
result_count: 3
results_reviewed: 3
outcome: "one public PDF with internal author field"
confidence: "high"
legal_basis: "authorized defensive assessment of owned domain"
notes: "No result outside owned domain was opened. Rate limits respected."
```

Resultado negativo tambem e informacao:

```text
"Nenhum resultado" nao prova que nao existe exposicao.
Pode significar:
- indice desatualizado;
- arquivo sem extensao padrao;
- pagina bloqueada por robots/politica do provedor;
- documento publicado em dominio de terceiro.
Registre a limitacao junto do resultado.
```

### 11.5.6 Sinais que merecem confirmacao interna

| Sinal | Pode ser | Nao prova |
|---|---|---|
| Nome de setor em metadado | Processo interno | Que o setor publicou de proposito |
| Caminho `/srv/share/` | Origem do arquivo | Que o servidor existe hoje |
| Versao de software antiga | Ferramenta usada | Que a versao esta em producao |
| Data recente em PDF | Exportacao recente | Que o conteudo e novo |
| Email em texto | Contato institucional | Que o endereco esta ativo |

Antes de escalar qualquer sinal, confirme com inventario interno autorizado. Isso evita incidentes falsos e conclusoes em cima de artefatos antigos.

---

## 11.6 Sanitizacao de documentos

Sanitizar e remover informacao desnecessaria antes de compartilhar. O objetivo e reducao de exposicao, nao esconder fatos ou alterar conteudo relevante.

### 11.6.1 Principios

```text
1. Preservar o original em cofre de evidencias.
2. Trabalhar sempre em copia.
3. Remover metadados e conteudo oculto.
4. Revisar o texto visivel.
5. Verificar a copia final com as mesmas ferramentas usadas na leitura.
6. Registrar quem sanitizou, quando e com quais ferramentas.
```

### 11.6.2 Fluxo recomendado

```text
original -> copia de trabalho -> revisao -> sanitizacao -> verificacao -> publicacao
   |             |                  |             |              |
   |             |                  |             |              +-- hash final
   |             |                  |             +-- log de transformacoes
   |             |                  +-- decisoes de remocao
   |             +-- analise restrita a VM
   +-- nunca alterado
```

### 11.6.3 Comandos de sanitizacao

```bash
# Example: create a metadata-free copy of a PDF
exiftool -all= EV-2026-0201.pdf -o EV-2026-0201_public.pdf
```

```bash
# Example: confirm that common metadata tags are gone
exiftool -a -u -g1 EV-2026-0201_public.pdf | head -n 40
```

```bash
# Example: hash original and sanitized copies
sha256sum EV-2026-0201.pdf EV-2026-0201_public.pdf >> ../logs/evidence.sha256
```

```bash
# Example: check the sanitized PDF is still structurally valid
qpdf --check EV-2026-0201_public.pdf
```

Limitacoes importantes:

```text
- exiftool remove campos de metadados suportados, nao necessariamente todo texto
  embutido em qualquer estrutura proprietaria;
- PDFs podem ter informacao em anotacoes, campos de formulario e XMP adicional;
- comentarios e alteracoes rastreadas em Office exigem revisao explicita;
- "achatar" um PDF para imagem remove texto pesquisavel e prejudica acessibilidade;
- sempre inspecione a copia final antes de publicar.
```

### 11.6.4 Revisao no aplicativo editorial

Mesmo apos comandos, use os recursos do aplicativo editor (por exemplo, inspetor de documento em editores de texto e propriedades em suites Office) para revisar:

```text
[ ] Autor e ultimo modificador
[ ] Comentarios e notas
[ ] Alteracoes rastreadas
[ ] Planilhas e colunas ocultas
[ ] Campos de formulario
[ ] Links externos e acoes incorporadas
[ ] Cabecalhos e rodapes
```

A revisao humana e parte do controle. Nenhum comando substitui leitura do que sera publicado.

### 11.6.5 Trade-offs da sanitizacao

| Opcao | Beneficio | Custo |
|---|---|---|
| Remover metadados | Reduz vazamento de autor/ambiente | Perde rastreabilidade interna |
| Achatar para imagem | Remove texto oculto e metadados | Perde busca e acessibilidade |
| Exportar como PDF/A | Maior estabilidade | Pode preservar campos indesejados |
| Reescrever documento | Controle total | Trabalho manual e risco de erro |

Escolha a opcao proporcional ao risco e documente a decisao.

### 11.6.6 Checklist de publicacao segura

```text
[ ] Original preservado e hasheado
[ ] Copia de trabalho isolada
[ ] Metadados removidos
[ ] Conteudo oculto revisado
[ ] Texto visivel revisado
[ ] Copia final verificada com exiftool/qpdf
[ ] Hash final registrado
[ ] Aprovacao editorial obtida
[ ] Data de publicacao registrada
```

---

## 11.7 Resposta inicial a vazamento

Quando uma exposicao e descoberta, o objetivo e conter e remediar, nao investigar curiosamente ou amplificar.

### 11.7.1 Etapas

```text
1. Detectar: registrar onde e quando o dado apareceu.
2. Triar: classificar tipo de dado e severidade provisoria.
3. Validar: confirmar com fonte interna autorizada.
4. Conter: remover publicacao, revogar link, bloquear exposicao.
5. Revogar/rotacionar: tratar credenciais expostas como comprometidas.
6. Notificar: acionar DPO, juridico, seguranca e lideranca conforme politica.
7. Documentar: manter evidencias, hashes e linha do tempo.
8. Aprender: ajustar processo para evitar repeticao.
```

### 11.7.2 Regra sobre credenciais expostas

```text
Nao usar a credencial encontrada para "testar" acesso.
Nao compartilhar o valor da credencial em canais amplos.
Nao tentar reverter ou reutilizar token vazado.
Sim: revogar, rotacionar, invalidar sessoes e registrar o incidente.
Sim: reportar ao responsavel pelo sistema e ao canal oficial de divulgacao.
```

Essa regra tambem orienta o capitulo 12, sobre codigo e cadeia de suprimentos.

### 11.7.3 Matriz de severidade inicial

| Tipo de dado | Impacto provavel | Severidade | Acao prioritaria |
|---|---|---|---|
| Nome de autor interno | Engenharia social | Baixa | Sanitizar documento |
| Lista de emails corporativos | Phishing direcionado | Media | Remover e orientar usuarios |
| Dados pessoais de terceiros | Violacao de privacidade | Alta | Acionar DPO/juridico |
| Segredo de API | Acesso indevido | Alta | Revogar e rotacionar imediatamente |
| Dado sensivel (saude/credito) | Dano a pessoa | Critica | Parar coleta e escalar |

### 11.7.4 Comunicacao

```yaml
tlp: "AMBER"
audience:
  - "security engineering"
  - "data protection officer"
  - "legal counsel"
distribution_note: "Do not redistribute outside authorized recipients."
redaction:
  - "mask personal names in executive summary"
  - "store full values only in restricted evidence folder"
```

Nao publique o conteudo do vazamento em canal publico "para avisar geral". Isso costuma causar mais dano do que o vazamento original.

### 11.7.5 Aspectos regulatorios

| Regime | Ponto relevante | Cuidado pratico |
|---|---|---|
| LGPD | Comunicacao de incidente conforme art. 48 | Registrar prazo razoavel e acionar DPO |
| LGPD | Dados sensiveis exigem cuidado reforcado | Evitar coleta desnecessaria |
| GDPR | Autoridade supervisora em ate 72h quando aplicavel (art. 33) | Avaliar risco com juridico |
| GDPR | Titular do dado quando houver risco alto (art. 34) | Comunicacao clara e sem detalhar exploracao |

Regras e prazos dependem de jurisdicao e interpretacao juridica. Este capitulo nao substitui assessoria legal.

### 11.7.6 Modelo de nota de incidente

```markdown
# Leak Intake Note — INC-2026-0201

## Detection
- Discovered at: 2026-12-18T09:10:00Z
- Source: public search result
- URL: https://example-public.example/file.pdf
- Evidence ID: EV-2026-0201

## Data Categories
- Corporate email addresses: yes
- Personal data of third parties: unknown, under review
- Credentials: no

## Immediate Actions
- [x] Page owner notified
- [x] Public link removed
- [x] Evidence hashed
- [ ] DPO consultation
- [ ] Metadata review of remaining published files

## Constraints
- No leaked credential use.
- No republication of exposed content.
- Access restricted to assigned responders.
```

---

## 11.8 LGPD, GDPR e tratamento de dados

Metadados podem ser dados pessoais. Nome de autor, email e identificadores internos entram na mesma categoria de cuidado dos dados visiveis.

### 11.8.1 Exemplos em documentos

| Dado | Onde aparece | Classificacao |
|---|---|---|
| Nome do autor | `Author`, `lastModifiedBy` | Dado pessoal |
| Email corporativo | Texto ou metadado | Dado pessoal |
| Caminho com nome de usuario | Campos internos | Dado pessoal indireto |
| IP em log anexo | Texto | Dado pessoal em varias jurisdicoes |
| CPF/RG em tabela | Texto | Dado pessoal sensivel a cuidado reforcado |
| Saude/politica/religiao | Texto | Dado sensivel (LGPD) / categoria especial (GDPR) |

### 11.8.2 Principios aplicaveis

```text
Finalidade: por que o dado esta sendo coletado?
Minimizacao: esse campo e realmente necessario?
Retencao: por quanto tempo sera mantido?
Seguranca: quem pode acessar e como esta protegido?
Transparencia interna: a coleta esta documentada?
```

### 11.8.3 Dados sensiveis

```text
Se o documento contem saude, religiao, orientacao sexual, opiniao politica,
filiacao sindical, biometria ou dados de crianca:
1. interrompa a analise detalhada;
2. registre apenas a categoria, nao os valores;
3. acione DPO/juridico;
4. avalie se a evidencia deve ser mantida sob restricao especial.
```

### 11.8.4 Controle pratico de campos

```yaml
allowed_fields:
  - "document title when public"
  - "corporate domain in email address"
  - "publication date"
masked_fields:
  - "personal names -> initials"
  - "email local part -> first character"
prohibited_fields:
  - "personal phone numbers"
  - "home addresses"
  - "sensitive category data"
retention_days: 30
legal_hold: false
```

---

## 11.9 Cadeia de custodia para documentos

### 11.9.1 Sequencia minima

```text
Recebimento -> Copia de trabalho -> Hash -> Inspecao -> Transformacoes -> Exportacao -> Armazenamento -> Acesso
```

### 11.9.2 Registro de evidencia

```yaml
evidence_id: "EV-2026-0201"
case_id: "CASE-2026-OSINT-020"
collected_at: "2026-12-18T09:15:00Z"
collector: "analyst-name"
source_type: "public-web"
source_url: "https://example-public.example/file.pdf"
method: "manual download from public page"
hash_sha256: "replace-with-hash"
file_type: "pdf"
metadata_summary: "Author field present; Producer field present."
confidence: "high"
pii_present: true
pii_handling: "masked in report; full copy in restricted folder"
legal_basis: "authorized defensive exposure assessment"
notes: "Original preserved; sanitized copy tracked separately."
```

### 11.9.3 Log de transformacoes

```yaml
transformations:
  - action: "metadata removal"
    tool: "exiftool -all= -o"
    input: "EV-2026-0201.pdf"
    output: "EV-2026-0201_public.pdf"
    timestamp: "2026-12-18T10:05:00Z"
    operator: "analyst-name"
  - action: "structure validation"
    tool: "qpdf --check"
    input: "EV-2026-0201_public.pdf"
    timestamp: "2026-12-18T10:07:00Z"
```

### 11.9.4 Armazenamento

```bash
# Example: keep evidence hashes in a signed-off log file
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-OSINT-020"
{
  echo "===== $(date -Iseconds) ====="
  sha256sum "$CASE_DIR/evidence/"*
} >> "$CASE_DIR/logs/evidence.sha256"
```

```text
Regras de armazenamento:
- cofre criptografado;
- acesso apenas a analista e revisor designado;
- registro de quem acessou e quando;
- prazo de retencao definido no plano do caso;
- exclusao segura apos aceitacao do relatorio, salvo legal hold.
```

---

## 11.10 Caso hipotetico autorizado

### 11.10.1 Cenario

O time de seguranca de uma organizacao recebeu um PDF institucional publicado no site. Uma pessoa avisou que o arquivo contem um nome de usuario interno no campo Author. O pedido e avaliar a exposicao, sanitizar e orientar o time editorial.

### 11.10.2 Declaracao

```yaml
case_id: "CASE-2026-OSINT-020"
objective: "Assess and remediate unintended metadata in a public institutional PDF"
authorized_by: "security ticket SEC-2026-210"
scope:
  - "one public PDF"
  - "public search results for the same domain"
out_of_scope:
  - "private systems"
  - "credential use"
  - "personal data of unrelated third parties"
constraints:
  - "no exploitation"
  - "no republication of exposed content"
  - "DPO consulted if personal data is confirmed"
```

### 11.10.3 PIRs

```text
PIR-1: Which metadata fields are present in the published PDF?
PIR-2: Are other similar files published with the same pattern?
PIR-3: Does the file contain personal data beyond the Author field?
PIR-4: Can a sanitized replacement be published safely?
```

### 11.10.4 Execucao resumida

```bash
# Example: case setup
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-OSINT-020"
mkdir -p "$CASE_DIR"/{evidence,logs,notes,exports,reports}

# Example: inspect and log metadata
{
  echo "===== $(date -Iseconds) metadata ====="
  exiftool -a -u -g1 "$CASE_DIR/evidence/EV-2026-0201.pdf"
} >> "$CASE_DIR/logs/collection.log"

# Example: sanitized replacement
exiftool -all= "$CASE_DIR/evidence/EV-2026-0201.pdf" \
  -o "$CASE_DIR/evidence/EV-2026-0201_public.pdf"
```

### 11.10.5 Achados hipoteticos

```yaml
- finding: "Author field contains an internal account name"
  confidence: "high"
  impact: "May support social engineering against staff."
  recommendation: "Replace file with sanitized copy and review publishing workflow."

- finding: "Producer field identifies a desktop editor"
  confidence: "high"
  impact: "Low on its own; useful only as context."
  recommendation: "Remove field where practical."

- finding: "No hardcoded credentials found in extracted strings"
  confidence: "medium"
  impact: "Reduces immediate severity; does not remove need for review."
  recommendation: "Keep evidence and close the PIR."
```

### 11.10.6 Conclusao

```text
O arquivo publicado continha metadados internos. Nao foi encontrada credencial.
A acao correta foi substituir o arquivo por copia sanitizada, registrar as
transformacoes e revisar o processo editorial. Nenhuma tentativa de acesso ou
uso de informacao interna foi realizada.
```

---

## 11.11 Checklists

### 11.11.1 Checklist de coleta segura

```text
[ ] Objetivo e autorizacao registrados
[ ] Fonte publica confirmada
[ ] URL e timestamp registrados
[ ] Arquivo coletado em VM isolada
[ ] Hash gerado
[ ] Metadados lidos antes de abrir em aplicativo rico
[ ] Nenhuma area restrita acessada
[ ] Nenhuma credencial utilizada
```

### 11.11.2 Checklist de analise

```text
[ ] Campos comuns inspecionados (Author, Creator, Producer, datas)
[ ] XMP verificado quando aplicavel
[ ] Conteudo oculto verificado em Office
[ ] strings usado apenas como pista
[ ] Confianca atribuida por achado
[ ] Dados pessoais identificados e minimizados
[ ] Nenhuma atribuicao de culpa baseada apenas em metadado
```

### 11.11.3 Checklist de sanitizacao

```text
[ ] Original preservado
[ ] Copia de trabalho utilizada
[ ] Metadados removidos
[ ] Conteudo oculto revisado
[ ] Copia final verificada
[ ] Hash final registrado
[ ] Transformacoes documentadas
[ ] Aprovacao obtida
```

### 11.11.4 Checklist de resposta a incidente

```text
[ ] Exposicao confirmada com fonte interna
[ ] Tipo de dado classificado
[ ] Severidade inicial atribuida
[ ] Publicacao removida ou restrita
[ ] Credenciais expostas revogadas/rotacionadas
[ ] DPO e juridico acionados quando aplicavel
[ ] Linha do tempo registrada
[ ] Plano de prevencao atualizado
```

---

## 11.12 Erros comuns

| Erro | Correcao |
|---|---|
| "Metadado diz Author, logo essa pessoa vazou" | Metadado e pista, nao atribuicao |
| "strings achou um caminho, logo existe servidor naquele endereco" | Confirmar com fonte autorizada |
| "PDF publico, posso abrir na maquina pessoal" | Usar VM isolada |
| "Removi metadados, entao o arquivo esta seguro" | Revisar conteudo oculto e verificar copia |
| "Vou testar a senha encontrada so uma vez" | Nao usar credencial exposta; revogar e reportar |
| "Vou republicar o vazamento para alertar" | Notificar canais internos; evitar amplificacao |
| "LGPD nao vale para dado publico" | Dado publico pode ser dado pessoal |

---

## Exercicios

1. Crie um PDF de teste com titulo ficticio e leia seus metadados com exiftool.
2. Compare a saida de `exiftool -a -u -g1` com `pdfinfo` para o mesmo arquivo.
3. Explique por que `strings` pode gerar falsos positivos em um PDF com fontes embedadas.
4. Liste tres componentes internos de um DOCX onde conteudo oculto pode aparecer.
5. Escreva tres consultas defensivas para o proprio dominio em busca de documentos indexados.
6. Descreva a fronteira entre descoberta publica e acesso indevido em um caso de link exposto.
7. Sanitize um arquivo de teste e verifique o resultado com exiftool e qpdf.
8. Monte uma matriz de severidade para quatro tipos de dado encontrados em documentos.
9. Redija uma nota de intake de incidente sem revelar valores sensiveis no resumo executivo.
10. Explique a diferenca entre revogar uma credencial e usa-la para "validar" o vazamento.

### Criterios de avaliacao dos exercicios

- O objetivo e a autorizacao estao documentados?
- O original foi preservado e hasheado?
- A analise evita atribuicao de culpa sem evidencia?
- Dados pessoais foram minimizados ou mascarados?
- A resposta prioriza conter, revogar e reportar?
- O relatorio evita amplificar o vazamento?

---

## Referencias

- ExifTool documentation, official tag reference and command-line options.
- qpdf documentation, QDF mode and inspection options.
- PDF specification references and XMP metadata guidance.
- OAIS and digital preservation guidance on provenance and fixity.
- FIRST, Traffic Light Protocol (TLP).
- LGPD — Lei 13.709/2018, especially data protection principles and incident communication.
- GDPR — Regulation (EU) 2016/679, especially articles 33 and 34.
- ENISA, guidance on incident handling and personal data protection.
- NIST, guidance on cryptographic hash use for evidence integrity.

As referencias completas e atualizadas por tema aparecem nos capitulos correspondentes.
