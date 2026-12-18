---
layout: default
title: "01-fundamentos-osint"
---

# Capitulo 1 — Fundamentos de OSINT

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Definir OSINT com precisao tecnica e distinguir de OSINF, HUMINT e outras disciplinas.
- Explicar o ciclo de inteligencia e mapear onde OSINT entra em cada etapa.
- Classificar fontes abertas por tipo, confiabilidade, risco e valor investigativo.
- Diferenciar coleta passiva, coleta ativa e acoes que deixam de ser OSINT.
- Aplicar criterios de legalidade, proporcionalidade e minimizacao antes de coletar.
- Avaliar qualidade de informacao usando confianca, corroboracao e rastreabilidade.
- Reconhecer vieses cognitivos que contaminam investigacoes.
- Montar um fluxo basico de OSINT com perguntas, coleta, registro e verificacao.
- Identificar usos legitimos de OSINT em seguranca, jornalismo, fraude e compliance.
- Usar um vocabulario comum para trabalhar com outros analistas.

---

## 1.1 O que e OSINT

OSINT (Open Source Intelligence) e o processo de coletar, processar, analisar e correlacionar informacoes obtidas de fontes abertas para produzir inteligencia acionavel, dentro de limites legais e eticos.

Essa definicao tem quatro partes importantes.

### 1.1.1 "Fontes abertas"

Fonte aberta nao significa "software open source". Significa fonte acessivel ao publico ou obtida por meios legitimos sem acesso nao autorizado.

Exemplos de fontes abertas:

- sites e paginas publicas;
- registros DNS, WHOIS/RDAP e certificados TLS publicos;
- perfis publicos em redes sociais;
- repositorios de codigo publicos;
- ofertas de emprego, documentos e metadados publicados;
- noticias, blogs, foruns publicos e comunicados;
- imagens e videos publicados publicamente;
- arquivos em caches/arquivos historicos publicos;
- bases de dados publicas governamentais ou comerciais.

Exemplos que NAO sao OSINT legitimo:

- banco de dados privado acessado com credencial roubada;
- mensagens privadas obtidas sem autorizacao;
- camera comprometida;
- sistema invadido para "coletar informacao";
- dados obtidos por extorsao, phishing ou engenharia social enganosa.

### 1.1.2 "Inteligencia", nao apenas informacao

Existe uma diferenca critica entre dado, informacao e inteligencia.

| Nivel | Definicao | Exemplo OSINT |
|---|---|---|
| Dado | Fato bruto sem contexto | `example.com` resolve para `203.0.113.10` |
| Informacao | Dado organizado com contexto | O dominio usa IP em ASN X e certificado emitido em data Y |
| Inteligencia | Informacao analisada para apoiar decisao | A infraestrutura publica indica exposicao compativel com campanha de phishing; bloquear e notificar |

Um erro comum em iniciantes e entregar "montanhas de dados" sem responder a pergunta do cliente/investigacao. OSINT profissional responde perguntas.

### 1.1.3 "Processo"

OSINT nao e uma ferramenta. Ferramenta e meio. O processo inclui:

1. definir pergunta;
2. planejar coleta;
3. coletar com rastreabilidade;
4. validar e normalizar;
5. analisar e correlacionar;
6. reportar com confianca;
7. recomendar acao defensiva.

### 1.1.4 "Limites legais e eticos"

A mesma tecnica pode ser legitima ou abusiva dependendo de autorizacao, finalidade, jurisdicao e impacto.

Exemplo:

```text
Cenario A (legitimo): equipe de seguranca coleta subdominios publicos da propria empresa
para identificar servidores esquecidos.

Cenario B (abusivo): mesma coleta e usada para selecionar alvos e invadir sistemas sem
autorizacao.
```

A tecnica de enumeracao nao muda; o contexto legal/etico muda completamente.

---

## 1.2 OSINT, OSINF e disciplinas relacionadas

OSINT e frequentemente confundida com termos proximos. A tabela abaixo ajuda a separar.

| Termo | Significado | Relacao com OSINT |
|---|---|---|
| OSINF | Open Source Information: informacao bruta de fonte aberta | OSINF vira OSINT apos processamento e analise |
| OSINT | Open Source Intelligence | Produto analitico baseado em fontes abertas |
| SOCMINT | Social Media Intelligence | Subconjunto de OSINT focado em redes sociais |
| GEOINT | Geospatial Intelligence | Pode usar fontes abertas (mapas, imagens) |
| IMINT | Imagery Intelligence | Pode usar imagens abertas |
| HUMINT | Human Intelligence | Fontes humanas; nao e OSINT por padrao |
| SIGINT | Signals Intelligence | Intercepcao de sinais; fora de OSINT |
| MASINT | Measurement and Signature Intelligence | Sensores/assinaturas; fora de OSINT |
| TECHINT | Technical Intelligence | Pode consumir OSINT como apoio |

### 1.2.1 Exemplo de OSINF para OSINT

OSINF:

```text
- Post publico: "voltando ao escritorio da Rua X"
- Foto publica com reflexo de cracha
- Horario: 2026-12-10 08:12
```

Analise:

```text
- Fonte unica, nao corroborada.
- Risco de erro de localizacao.
- Pode expor rotina de pessoa.
```

OSINT responsavel:

```text
Achado: ha indicio publico de exposicao de rotina/localizacao.
Confianca: baixa a media (dependendo de corroboracao).
Acao recomendada: orientar usuario sobre privacidade e reduzir exposicao.
Nao fazer: publicar endereco, identidade ou rotina detalhada.
```

---

## 1.3 O ciclo de inteligencia

O ciclo de inteligencia e um modelo para transformar necessidade em decisao. Existem varias versoes (militar, governo, privado). Para OSINT aplicado, uma versao pratica e:

```text
+-----------+    +-----------+    +-----------+    +-----------+
| Direction | -> | Collection| -> | Processing| -> | Analysis  |
| (Planejar)|    | (Coletar) |    | (Tratar)  |    | (Analisar)|
+-----------+    +-----------+    +-----------+    +-----------+
      ^                                                   |
      |                                                   v
+-----------+                                      +-----------+
| Feedback  | <----------------------------------- | Dissemin. |
| (Ajustar) |                                      | (Reportar)|
+-----------+                                      +-----------+
```

### 1.3.1 Direction / Planejamento

Pergunta central: **o que precisamos saber?**

Saidas:

- objetivo;
- PIRs;
- escopo;
- restricoes legais;
- fontes candidatas;
- prazo;
- formato de entrega.

Exemplo:

```yaml
objective: "Identify public assets exposing administrative panels"
pirs:
  - "Which subdomains resolve to active hosts?"
  - "Which hosts expose admin/login panels?"
  - "Which exposures are owned by the organization?"
constraints:
  - "Passive collection only"
  - "No authentication attempts"
  - "No exploitation"
```

### 1.3.2 Collection / Coleta

Pergunta central: **onde a informacao pode ser obtida de forma legitima?**

Boas praticas:

- registrar URL, data/hora e query;
- capturar evidencias minimas;
- evitar coleta excessiva;
- respeitar limites tecnicos e legais.

### 1.3.3 Processing / Processamento

Pergunta central: **como tornar os dados utilizaveis sem perder rastreabilidade?**

Atividades:

- normalizar datas, dominios, IPs, usernames;
- deduplicar;
- extrair metadados;
- calcular hashes;
- indexar evidencias.

Exemplo de normalizacao:

```text
Entrada:  "HTTPS://WWW.Example.COM/login"
Normalizado: "https://example.com/login"
```

### 1.3.4 Analysis / Analise

Pergunta central: **o que isso significa para a decisao?**

Atividades:

- comparar fontes;
- identificar padroes;
- avaliar confianca;
- separar fato de hipotese;
- identificar lacunas.

### 1.3.5 Dissemination / Disseminacao

Pergunta central: **quem precisa saber, e como?**

Um bom relatorio OSINT tem:

- resumo executivo;
- escopo e metodo;
- achados com evidencias;
- confianca por achado;
- impacto;
- recomendacoes;
- anexos tecnicos.

### 1.3.6 Feedback

Depois do report, novas perguntas surgem:

- o achado foi remediado?
- apareceu nova exposicao?
- a fonte era confiavel?
- o processo coletou dados demais?

---

## 1.4 Tipos de fontes OSINT

Classificar fontes ajuda a escolher metodo e avaliar risco.

### 1.4.1 Por natureza da fonte

| Categoria | Exemplos | Valor | Risco comum |
|---|---|---|---|
| Web publica | Sites, blogs, docs | Contexto e confirmacao | Conteudo desatualizado |
| Registros tecnicos | DNS, WHOIS, CT, ASN | Mapeamento de infraestrutura | Atribuicao incorreta |
| Redes sociais | Perfis, posts, grupos publicos | Contexto social/temporal | Falso positivo, viés |
| Repositorios de codigo | GitHub, GitLab | Exposicao tecnica | Segredos sensiveis |
| Arquivos publicos | PDF, DOCX, XLSX | Metadados e vazamentos | PII acidental |
| Midia | Imagens, videos | Verificacao GEOINT/IMINT | Manipulacao/deepfake |
| Bases governamentais | Diarios oficiais, registros | Confirmacao institucional | Cobertura incompleta |
| Comercial | Shodan/Censys/ZoomEye (dados) | Visao de exposicao | Termos de uso/licenca |
| Dark/deep sources | Paste sites, forums | Sinais de vazamento | Conteudo ilegal/risco |

### 1.4.2 Por acesso

| Tipo | Descricao | Exemplo |
|---|---|---|
| Publico sem login | Acesso direto | Pagina institucional |
| Publico com conta | Requer conta, mas conteudo e publico | Rede social |
| Publico pago | Fonte comercial licenciada | Base de dados comercial |
| Restrito | Nao aberto | Painel interno (fora de OSINT) |

Ter conta nao transforma dado privado em dado OSINT. O criterio e acesso legitimo e natureza publica/licenciada da fonte.

### 1.4.3 Por estabilidade

| Tipo | Exemplo | Implicacao |
|---|---|---|
| Estavel | Registro WHOIS | Pode mudar, mas tende a persistir |
| Dinamico | Post em rede social | Pode ser apagado rapidamente |
| Efemero | Story/stream | Captura e hash sao criticos |

### 1.4.4 Por formato

| Formato | Exemplo | Ferramenta comum |
|---|---|---|
| HTML | Pagina web | browser, curl, parser |
| JSON | API publica | curl, jq, python |
| CSV | Export de plataforma | python, csvkit |
| Imagem | JPG/PNG | exiftool, reverse image |
| PDF/Office | Documento publico | exiftool, strings, parser |
| DNS/texto | Registros | dig, whois, rdap |

---

## 1.5 Coleta passiva, coleta ativa e fronteiras

Uma das fronteiras mais importantes em OSINT e o grau de interacao com o alvo.

### 1.5.1 Coleta passiva

Nao interage diretamente com o ativo do alvo de forma perceptivel, ou usa intermediarios/fontes de terceiros.

Exemplos:

- consultar registros DNS publicos em resolvedor recursivo;
- buscar certificado em CT logs;
- consultar archive publico;
- analisar pagina ja indexada.

Vantagens:

- menor risco operacional;
- menor chance de impacto;
- melhor para inicio de caso.

Limites:

- dados podem estar desatualizados;
- pode faltar detalhe.

### 1.5.2 Coleta ativa

Interage diretamente com sistema/servico do alvo.

Exemplos:

- acessar site do alvo com navegador;
- fazer requisicao HTTP direta;
- resolver DNS consultando nameserver do alvo.

Essas acoes podem ser legitimas, mas exigem cuidado: autorizacao, taxa, termos, e impacto.

### 1.5.3 Fora de OSINT (ou zona de alto risco)

- brute force;
- login com credenciais de terceiros;
- exploração de vulnerabilidade;
- bypass de CAPTCHA para abuso;
- scraping agressivo que degrade servico;
- engenharia social ativa.

### 1.5.4 Matriz de risco de coleta

| Acao | Categoria | Risco | Precisa autorizacao formal? |
|---|---|---|---|
| Buscar dominio em CT log | Passiva | Baixo | Normalmente nao, mas registre escopo |
| Ler pagina publica institucional | Ativa leve | Baixo | Depende do contexto |
| Rodar scanner agressivo em host | Ativa intrusiva | Alto | Sim |
| Testar senhas vazadas em login | Abusiva | Muito alto | Nao fazer |
| Baixar dump exposto com dados pessoais | Sensivel | Alto | Exige base legal e tratamento |

O fato de algo estar "tecnicamente possivel" nao o torna aceitavel.

---

## 1.6 Valor de OSINT para defesa

OSINT nao serve apenas para investigar terceiros. O maior valor para muitas organizacoes e defensivo.

### 1.6.1 Casos de uso defensivos

| Caso de uso | Pergunta | Beneficio |
|---|---|---|
| Attack surface management | O que esta exposto publicamente? | Reduz superficie de ataque |
| Brand protection | Alguem esta usando nossa marca? | Detecta phishing/fraude |
| Leak detection | Ha documentos/segredos publicos? | Resposta rapida |
| Executive protection | Ha exposicao sensivel de executivos? | Reduz risco fisico/digital |
| Threat intelligence | Que infraestrutura adversaria e publica? | Melhor bloqueio/deteccao |
| Due diligence | O parceiro tem sinais de risco publico? | Decisao informada |
| Incident response | Este IOC aparece em fontes abertas? | Contexto e priorizacao |

### 1.6.2 Exemplo: inventario de exposicao

```bash
# Example: passive/public discovery starting points (authorized self-assessment)
# 1) DNS records
dig +short A example.org
dig +short MX example.org
dig +short TXT example.org

# 2) Certificate transparency query via public endpoint (example format)
curl -s "https://crt.sh/?q=%25.example.org&output=json" | jq '.[0:5]'

# 3) Public web metadata
curl -I https://example.org
```

Esses comandos nao exploram vulnerabilidade. Eles observam exposicao publica. Ainda assim, o resultado pode conter dados sensiveis e deve ser tratado com cuidado.

### 1.6.3 Exemplo: busca de segredo vazado no GitHub (defensivo)

```text
Objetivo legitimo: encontrar possivel chave publica/segredo da propria organizacao
exposto por engano.
Acao correta: validar, revogar/rotacionar credencial, abrir incidente, remover fonte.
Acao incorreta: usar a credencial para acessar sistemas.
```

---

## 1.7 Atributos de qualidade da inteligencia

Nem todo achado OSINT tem o mesmo valor. Use atributos de qualidade.

### 1.7.1 Confiabilidade da fonte

| Grau | Descricao | Exemplo |
|---|---|---|
| A | Totalmente confiavel | Registro oficial publicado pela propria entidade |
| B | Geralmente confiavel | Fonte tecnica reconhecida |
| C | Razoavelmente confiavel | Midia estabelecida com historico |
| D | Normalmente nao confiavel | Forum anonimo sem verificacao |
| E | Nao confiavel | Fonte conhecida por fraude |
| F | Nao avaliavel | Fonte nova sem historico |

### 1.7.2 Credibilidade da informacao

| Grau | Descricao | Exemplo |
|---|---|---|
| 1 | Confirmada por outras fontes | Mesmo dado em DNS + CT + site oficial |
| 2 | Provavelmente verdadeira | Fonte boa, sem contradicao |
| 3 | Possivelmente verdadeira | Plausivel, mas incompleta |
| 4 | Duvidosa | Contradicoes ou lacunas |
| 5 | Improvavel | Inconsistente com evidencias |
| 6 | Nao avaliavel | Sem base para julgar |

### 1.7.3 Matriz de confianca pratica

```text
Confianca = qualidade da fonte + corroboracao + frescor + contexto
```

Exemplo:

```yaml
finding: "subdomain admin.example.org exists"
source_quality: "B"
corroboration:
  - "CT log entry"
  - "DNS A record"
  - "HTTP title contains admin login"
freshness: "2026-12-18"
confidence: "high"
notes: "Existence confirmed; ownership still needs business validation."
```

### 1.7.4 Niveis de certeza na linguagem

Use linguagem proporcional:

| Evite | Prefira |
|---|---|
| "Com certeza e o criminoso" | "A evidencia indica possivel associacao" |
| "Essa pessoa e dona da conta" | "O username coincide; titularidade nao confirmada" |
| "Foi vazado pelo funcionario X" | "O documento contem metadados associados ao usuario X" |
| "Ataque confirmado" | "Comportamento compativel com atividade maliciosa" |

---

## 1.8 Vieses cognitivos em OSINT

OSINT falha com frequencia por erro humano, nao por falta de ferramenta.

### 1.8.1 Vieses comuns

| Vies | Como aparece | Mitigacao |
|---|---|---|
| Confirmacao | Buscar apenas dados que confirmam hipotese | Definir PIRs e hipoteses alternativas |
| Ancoragem | Ficar preso ao primeiro achado | Reavaliar com fontes independentes |
| Disponibilidade | Supervalorizar caso recente/viral | Usar base historica e criterio |
| Atribuicao | Assumir autoria por coincidencia | Exigir evidencias fortes de titularidade |
| Automacao | Confiar cegamente em ferramenta | Validar manualmente amostras |
| Sobrecoleta | Coletar tudo "por garantia" | Minimizacao e escopo |
| Espelho | Achar que alvo pensa como voce | Considerar contexto cultural/local |

### 1.8.2 Exemplo de falso positivo por username

```text
Username encontrado: "joaosilva_dev"
Plataformas: GitHub, Instagram, forum de jogos

Conclusao apressada (errada):
"Todas as contas pertencem a mesma pessoa."

Avaliacao correta:
- Nome comum.
- Sem links cruzados.
- Fotos diferentes.
- Linguas e horarios diferentes.
- Nenhum identificador unico compartilhado.

Confianca de mesma titularidade: baixa.
```

### 1.8.3 Checklist anti-viés

```text
[ ] Escrevi a hipotese principal
[ ] Escrevi pelo menos uma hipotese alternativa
[ ] Busquei evidencia que contradiz minha hipotese
[ ] Separei fato, inferencia e opiniao
[ ] Marquei confianca de cada achado
[ ] Pedi revisao de outro analista quando possivel
```

---

## 1.9 Modelo de entidades, observaveis e relacoes

Para correlacionar OSINT com consistencia, use um modelo simples: entidades, observaveis e relacoes.

### 1.9.1 Entidades

Entidades sao "coisas" sobre as quais voce quer aprender algo.

Exemplos:

- dominio: `example.org`;
- pessoa (somente quando legitimo e necessario): `nome publico`;
- organizacao: `Empresa Exemplo`;
- produto: `Produto X`;
- campanha: `Campanha de phishing Y`;
- infraestrutura: `servidor Z`;
- documento: `arquivo publico.pdf`.

### 1.9.2 Observaveis

Observaveis sao caracteristicas detectadas.

Exemplos:

- IP: `203.0.113.10`;
- hash SHA256;
- email publico;
- username;
- URL;
- titulo de pagina;
- certificado TLS;
- metadado de documento.

### 1.9.3 Relacoes

Relacoes conectam entidades e observaveis.

Exemplos:

```text
example.org --resolves_to--> 203.0.113.10
203.0.113.10 --hosted_in--> ASN64500
example.org --uses_certificate--> cert:abc123
cert:abc123 --covers--> www.example.org
employee_public_profile --mentions--> example.org
```

### 1.9.4 Por que esse modelo importa

Sem modelo, a analise vira lista de achados. Com modelo, voce consegue:

- criar grafos;
- detectar pontos centrais;
- medir confianca por relacao;
- reutilizar dados em novos casos;
- evitar duplicacao;
- gerar relatorios consistentes.

### 1.9.5 Exemplo em JSON

```json
{
  "entity": {
    "id": "ENT-0001",
    "type": "domain",
    "value": "example.org"
  },
  "observables": [
    {"type": "ipv4", "value": "203.0.113.10"},
    {"type": "sha256", "value": "0f4a..."}
  ],
  "relations": [
    {
      "from": "example.org",
      "to": "203.0.113.10",
      "type": "resolves_to",
      "confidence": "high",
      "source": "DNS query",
      "collected_at": "2026-12-18T10:00:00Z"
    }
  ]
}
```

---

## 1.10 Escopo, autorizacao e limites

OSINT pode ser conduzido sem autorizacao especifica quando a finalidade e legitima e a coleta e passiva/publica. Mesmo assim, escopo escrito protege o analista.

### 1.10.1 Elementos do escopo

```text
- Objetivo:
- Perguntas que devem ser respondidas:
- Organizacoes/dominios/pessoas incluidas:
- Fontes permitidas:
- Fontes vedadas:
- Tecnicas permitidas:
- Tecnicas vedadas:
- Periodo:
- Tipos de dado coletados:
- Dados sensiveis: como tratar?
- Formato de entrega:
```

### 1.10.2 Exemplo de declaracao de escopo

```text
Este trabalho e uma avaliacao defensiva autorizada de exposicao publica de
assets da organizacao Exemplo. A coleta usa apenas fontes publicas tecnicas
e nao realiza tentativas de login, exploracao de vulnerabilidades ou acesso
a sistemas restritos. Nao serao coletados dados pessoais de terceiros alem
do minimo necessario para descrever exposicao institucional.
```

### 1.10.3 Frases que exigem cautela

| Frase do solicitante | Interpretacao correta |
|---|---|
| "Descubra tudo sobre fulano" | Resultado amplo demais; refute e proponha PIRs |
| "Ache o endereco da pessoa" | Possivel doxxing; recuse ou limite a contexto legitimo |
| "Bypass do login so pra ver" | Nao e OSINT; recuse |
| "Use qualquer metodo" | Exige limites claros |
| "É só um teste" | Ainda exige autorizacao |

### 1.10.4 Modelo de recusa responsavel

```text
Modelo:
1. Agradeça o pedido.
2. Explique o limite etico/legal de forma objetiva.
3. Ofereça alternativa legitima.

Exemplo:
"Nao posso ajudar a localizar o endereco residencial de uma pessoa.
Posso ajudar a revisar a exposicao publica da empresa e propor acoes para
reduzir risco de doxxing contra colaboradores."
```

---

## 1.11 Coleta minima e tratamento de dados pessoais

Mesmo dados publicos podem ser dados pessoais. LGPD e GDPR nao deixam de existir porque algo esta indexado.

### 1.11.1 Dados pessoais em OSINT

Exemplos:

- nome;
- email;
- telefone;
- endereco;
- foto;
- localizacao;
- identificadores online;
- dados profissionais;
- metadados que identificam pessoa.

### 1.11.2 Dados sensiveis

Cuidado redobrado com:

- origem racial/etnica;
- saude;
- religiao;
- orientacao sexual;
- dados biometricos;
- informacao genetica;
- opiniao politica;
- filiacao sindical;
- dados de crianca/adolescente.

Em muitos casos, a melhor acao e **nao coletar** ou **anonimizar imediatamente**.

### 1.11.3 Minimizacao pratica

```text
Necessario: "este documento publico contem emails corporativos?"
Nao necessario: "quais são os hobbies de cada pessoa listada?"
```

Se o caso e sobre exposicao corporativa, registre o dominio do email e formas de contato institucional, mas evite guardar detalhes pessoais irrelevantes.

### 1.11.4 Retencao

Defina desde o inicio:

```yaml
retention_days: 30
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
deletion: "secure delete after report acceptance"
exception: "legal hold if required"
```

### 1.11.5 Mascaramento em relatorios

Exemplo:

```text
Antes: maria.silva@empresa.com
Depois: m***@empresa.com
```

Use mascaramento quando a identificacao completa nao for necessaria para a decisao.

---

## 1.12 Metodo pratico de verificacao

Verificacao e o coracao do OSINT responsavel.

### 1.12.1 Regra das tres perguntas

Para cada achado, pergunte:

1. **Origem**: de onde veio?
2. **Contexto**: em que circunstancia foi publicado?
3. **Corroboracao**: outra fonte independente confirma?

### 1.12.2 Metodo de corroboracao

```text
Fonte primaria: site oficial da organizacao.
Fonte secundaria: registro DNS publico.
Fonte terciaria: noticia independente.

Se as tres apontam o mesmo dominio, confianca alta.
Se apenas um forum anonimo aponta, confianca baixa.
```

### 1.12.3 Datas e fusos

Erros de fuso horario sao comuns em OSINT.

```text
Post: 2026-12-18 23:30 (UTC-3)
Servidor: 2026-12-19 02:30 UTC
```

Mesmo instante, aparencia diferente. Sempre registre timezone.

```bash
# Example: convert timestamp with GNU date
date -d "2026-12-18 23:30 -0300" -u '+%Y-%m-%dT%H:%M:%SZ'
```

### 1.12.4 Frescor da informacao

Um WHOIS antigo pode nao refletir o dono atual. Um post antigo pode nao representar situacao atual.

Pergunte:

- Quando foi coletado?
- Quando foi publicado?
- A fonte e atualizada?
- Existe versao mais recente?

### 1.12.5 Criterio para promover confianca

```text
Baixa -> Media:
  uma fonte adicional independente.

Media -> Alta:
  duas ou mais fontes independentes + contexto coerente + sem contradicao.

Qualquer nivel -> Nao confirmada:
  surgimento de evidencia contraditoria relevante.
```

---

## 1.13 Ferramentas e o erro da "ferramenta unica"

Iniciantes costumam procurar a "ferramenta que faz tudo". Ela nao existe. Cada ferramenta tem fonte, modelo e limitacao.

### 1.13.1 Categorias

| Categoria | Exemplos | Uso principal |
|---|---|---|
| Busca | Google, Bing, DuckDuckGo | Descoberta inicial |
| DNS/redes | dig, whois, rdap, amass | Infraestrutura |
| Certificados | crt.sh, certspotter | Subdominios/historico |
| Web | curl, wget, navegador | Conteudo publico |
| SOCMINT | plataformas publicas | Perfis/posts |
| Imagens | exiftool, TinEye/Google Images | Metadados/reversa |
| Automacao | Maltego, Recon-ng, SpiderFoot | Correlacao/pipeline |
| Notas | Obsidian, Joplin, Markdown | Rastreabilidade |
| Visualizacao | Gephi, yEd, Mermaid | Grafos |

### 1.13.2 Regra de ouro

```text
Ferramenta gera pista. Analista gera conclusao.
```

### 1.13.3 Validacao de ferramenta

Antes de confiar em uma ferramenta, descubra:

- quais fontes ela usa;
- se sao publicas/licenciadas;
- como trata erros;
- se registra timestamp;
- se permite export;
- se faz cache;
- se ha risco de taxa/abuso;
- se o resultado pode conter dados de terceiros.

### 1.13.4 Exemplo de saida suspeita

```text
Ferramenta X diz: example.org -> 192.0.2.1
Validacao:
dig A example.org mostra 203.0.113.10
Explicacao possivel: cache antigo, CDN, resultado de terceiro, erro de parser.
Acao: marcar conflito e nao promover confianca.
```

---

## 1.14 Caso pratico introdutorio (ficticio autorizado)

### 1.14.1 Cenario

Voce faz parte do time de seguranca da Empresa Exemplo. Recebeu o seguinte pedido:

```text
"Identifique exposicoes publicas basicas do dominio exemplo.org e produza um
relatorio curto com evidencias e recomendacoes."
```

### 1.14.2 Passo 1: declarar objetivo e limites

```yaml
case_id: "CASE-OSINT-001"
objective: "Identify basic public exposure of exemplo.org"
authorized_by: "security ticket SEC-100"
scope:
  - "exemplo.org"
  - "www.exemplo.org"
methods_allowed:
  - "public DNS"
  - "public certificate transparency"
  - "public HTTP headers"
methods_not_allowed:
  - "vulnerability scanning"
  - "login attempts"
  - "credential use"
```

### 1.14.3 Passo 2: formular PIRs

```text
PIR-1: Which public DNS records exist for exemplo.org?
PIR-2: Which subdomains appear in certificate transparency logs?
PIR-3: Which HTTP security headers are exposed on public website?
PIR-4: Is there evidence of accidental public document exposure?
```

### 1.14.4 Passo 3: coletar com log

```bash
# Example: basic passive/technical collection
CASE_DIR="$HOME/osint-lab/cases/CASE-OSINT-001"
mkdir -p "$CASE_DIR"/{evidence,logs,notes,reports}

LOG="$CASE_DIR/logs/collection.log"
{
  echo "===== $(date -Iseconds) DNS A ====="
  dig +short A exemplo.org
  echo "===== $(date -Iseconds) HTTP headers ====="
  curl -sSI https://exemplo.org | head -n 20
} >> "$LOG"

sha256sum "$LOG" > "$LOG.sha256"
```

### 1.14.5 Passo 4: analisar

Exemplo hipotetico de resultados:

```text
A: 203.0.113.10
MX: mail.exemplo.org
TXT: v=spf1 include:_spf.exampleprovider.com ~all
Headers: missing Content-Security-Policy
```

Achados:

```yaml
- finding: "SPF record published"
  confidence: "high"
  impact: "Expected; verify alignment with email provider."

- finding: "CSP header absent on main site"
  confidence: "high"
  impact: "May increase risk of XSS-related abuse depending on app design."
  recommendation: "Evaluate CSP rollout in report-only mode."
```

### 1.14.6 Passo 5: reportar com responsabilidade

```markdown
# Public Exposure Summary — exemplo.org

## Objective
Assess basic public technical exposure under authorized ticket SEC-100.

## Method
Public DNS queries, certificate transparency lookup, public HTTP header review.
No authentication attempts or active exploitation were performed.

## Findings
1. SPF record published (confidence: high).
2. CSP header absent on main site (confidence: high).

## Recommendations
- Review email authentication alignment.
- Evaluate CSP in report-only mode before enforcement.
```

Esse formato evita conclusoes excessivas e deixa claro o que foi feito.

---

## 1.15 Erros iniciais mais comuns

### 1.15.1 Coletar sem pergunta

```text
Errado: "Vou buscar tudo sobre a empresa."
Certo: "Vou responder se existem subdominios publicos com painel administrativo."
```

### 1.15.2 Confundir coincidencia com evidencia

```text
Errado: "Mesmo nome, mesma pessoa."
Certo: "Mesmo nome; titularidade nao confirmada."
```

### 1.15.3 Ignorar contexto

```text
Errado: "Esse IP pertence ao alvo."
Certo: "Esse IP foi observado resolvendo o dominio na data X; pode ser CDN/terceiro."
```

### 1.15.4 Excesso de coleta

```text
Errado: baixar milhares de perfis "para analisar depois".
Certo: coletar apenas campos necessarios ao PIR.
```

### 1.15.5 Ferramenta sem auditoria

```text
Errado: rodar script desconhecido em maquina pessoal.
Certo: revisar codigo, usar VM, registrar versao e saida.
```

---

## 1.16 Revisao final do capitulo

Antes de avancar, confirme os pontos abaixo:

```text
[ ] OSINT produz inteligencia, nao apenas dados.
[ ] Fonte aberta exige contexto legal/etico.
[ ] Ciclo de inteligencia orienta o trabalho.
[ ] PIRs evitam sobrecoleta.
[ ] Coleta passiva e ativa tem riscos diferentes.
[ ] Confianca depende de fonte, corroboracao e contexto.
[ ] Vieses precisam de controle explicito.
[ ] Dados pessoais exigem minimizacao.
```

Continue para o proximo capitulo com o seguinte habito: antes de usar qualquer ferramenta, escreva a pergunta que ela deve responder.

---

## Exercicios

1. Classifique cada item como dado, informacao ou inteligencia:
   - `203.0.113.10`;
   - `dominio resolve para IP em ASN conhecido`;
   - `bloquear IP por padrao compativel com campanha`.

2. Transforme o pedido vago "investigue a empresa X" em tres PIRs mensuraveis.

3. Para cada acao, classifique como passiva, ativa leve ou fora do escopo OSINT:
   - consultar WHOIS;
   - acessar pagina publica;
   - testar senhas em login;
   - consultar CT logs;
   - rodar scanner agressivo.

4. Monte uma tabela de confianca para tres achados hipoteticos.

5. Escreva uma recusa responsavel para um pedido de localizacao residencial de pessoa.

6. Crie um plano de retencao para um caso com documentos publicos e emails corporativos.

7. Identifique dois vieses possiveis em uma investigacao baseada apenas em usernames.

8. Documente um fluxo de coleta de 5 comandos com logging e hash.

---

## Referencias

- NIST SP 800-150, Guide to Cyber Threat Information Sharing.
- NATO/OSINT terminology references and intelligence cycle models.
- FIRST, Traffic Light Protocol (TLP).
- OWASP Threat Intelligence guidance.
- ENISA Threat Intelligence and data protection guidance.
- LGPD — Lei 13.709/2018.
- GDPR — Regulation (EU) 2016/679.
