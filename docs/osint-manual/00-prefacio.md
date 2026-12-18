---
layout: default
title: "00-prefacio"
---

# Prefacio — Manual de OSINT: do zero ao avancado

> *"Informacao publica nao significa informacao sem consequencias."*

---

## 1. Por que este manual existe

Open Source Intelligence (OSINT) deixou de ser uma disciplina restrita a agencias de inteligencia e passou a fazer parte do cotidiano de equipes de seguranca, jornalistas, analistas de fraude, pesquisadores, advogados, respondedores de incidentes e profissionais de compliance. Ao mesmo tempo, a quantidade de dados publicos cresceu de forma brutal: registros DNS, certificados TLS, repositórios de codigo, perfis sociais, imagens, documentos indexados, metadados, vazamentos, foruns e arquivos historicos.

O problema nao e falta de dados. O problema e transformar dados publicos em inteligencia util, verificavel e eticamente coletada.

Este manual existe para fechar essa lacuna com uma abordagem pratica e responsavel. O objetivo nao e ensinar invasao, perseguicao ou exposicao de pessoas. O objetivo e ensinar como conduzir investigacoes OSINT legitimas, reproduziveis e defensaveis, com foco em:

- seguranca defensiva e reducao de superficie de exposicao;
- investigacao autorizada e resposta a incidentes;
- verificacao de informacoes e jornalismo responsavel;
- due diligence, antifraude e compliance;
- protecao de pessoas, organizacoes e infraestrutura.

OSINT e uma capacidade poderosa. Poder sem metodo gera ruido. Poder sem etica gera dano.

### 1.1 O que este livro cobre

Este manual vai do zero ao avancado. Ele comeca pelos fundamentos (o que e OSINT, o que nao e, limites legais e eticos), passa por metodologia, OPSEC do investigador, laboratorio, coleta em fontes abertas, analise/correlacao e termina com relatorios, compliance e defesa.

Ao longo dos capitulos, voce vai encontrar:

- fluxos de coleta reproduziveis;
- comandos e scripts de exemplo;
- checklists operacionais;
- criterios de verificacao e confianca;
- exemplos de uso legitimo e de uso indevido;
- casos publicos e licoes aprendidas;
- controles para reduzir risco legal e de privacidade.

### 1.2 O que este livro nao e

Este livro nao e:

- um guia de doxxing;
- um manual de stalking ou vigilância ilegal;
- um kit para invadir contas, sistemas ou redes;
- um atalho para contornar controles de acesso;
- uma promessa de anonimato absoluto.

Quando uma tecnica pode causar dano, o capitulo explica o risco, o limite etico e a alternativa defensiva. Se uma acao exige autorizacao, consentimento, ordem judicial ou base legal especifica, isso sera dito explicitamente.

---

## 2. Principios eticos e legais

OSINT trabalha com fontes abertas, mas "aberto" nao significa "livre de regras". A coleta, o armazenamento, a correlacao e a publicacao de dados podem gerar impacto real sobre pessoas e organizacoes.

### 2.1 Principios nao negociaveis

| Principio | Significado pratico | Exemplo correto | Exemplo incorreto |
|---|---|---|---|
| Legalidade | Atuar dentro da lei e com base legitima | Coletar dados publicos para due diligence autorizada | Acessar area restrita por credencial vazada |
| Proporcionalidade | Coletar apenas o necessario | Buscar perfis publicos relacionados ao incidente | Coletar toda a vida pessoal de um alvo |
| Minimizacao | Evitar excesso de dados sensiveis | Registrar apenas evidencias relevantes | Baixar e guardar dados pessoais sem necessidade |
| Finalidade | Ter objetivo legitimo e documentado | Investigar exposicao de dominio corporativo | "Investigar" por curiosidade maliciosa |
| Transparencia interna | Documentar o que foi feito e por que | Manter log de coleta e fontes | Coletar sem trilha de auditoria |
| Nao maleficencia | Nao causar dano desnecessario | Reportar exposicao ao responsavel | Publicar dados para humilhar alguem |
| Verificacao | Nao tratar dado como fato sem confirmar | Cruzar fontes e marcar confianca | Assumir que um perfil homonimo e o alvo |
| Seguranca | Proteger evidencias e dados coletados | Criptografar e controlar acesso | Salvar dossiê em pasta publica |

### 2.2 Perguntas obrigatorias antes de coletar

Antes de iniciar qualquer coleta, responda por escrito:

1. Qual e o objetivo legitimo da investigacao?
2. Quem autorizou esta investigacao?
3. Qual e a base legal ou contratual para a coleta?
4. Quais dados sao estritamente necessarios?
5. Quais dados sao sensiveis e como serao protegidos?
6. Qual e o prazo de retencao?
7. Quem tera acesso ao resultado?
8. Existe risco de dano a terceiros?
9. Como a informacao sera verificada?
10. Como o resultado sera reportado com responsabilidade?

Se voce nao consegue responder essas perguntas, nao inicie a coleta.

### 2.3 Legalidade nao e um checklist global

Leis variam por pais, estado, contrato e contexto. Este manual usa uma abordagem de cuidado e aponta categorias comuns de risco, mas nao substitui assessoria juridica.

Areas que frequentemente exigem atencao:

- **Protecao de dados pessoais**: LGPD (Brasil), GDPR (UE), CCPA/CPRA (California) e normas setoriais.
- **Acesso indevido**: leis contra acesso nao autorizado, fraude computacional e violacao de termos com impacto legal.
- **Contratos e termos de servico**: violacao de ToS pode gerar consequencia civil/contratual.
- **Propriedade intelectual**: coleta massiva de conteudo pode infringir direitos.
- **Sigilo e confidencialidade**: dados expostos publicamente podem ainda ter restricao de uso.
- **Assedio e stalking**: monitoramento persistente de pessoa pode ser crime.
- **Provas e cadeia de custodia**: coleta mal documentada pode invalidar evidencia.

### 2.4 Regra pratica de autorizacao

Use esta regra simples:

```text
Se voce precisa fingir ser outra pessoa, burlar um controle, explorar uma falha,
ou acessar algo que claramente nao foi publicado para voce, isso nao e OSINT.
```

OSINT usa fontes abertas e observacao legitima. Engenharia social ativa, phishing, credential stuffing, brute force, exploração de vulnerabilidade e acesso a paineis privados estao fora do escopo etico deste manual.

### 2.5 Modelo de decisao etica

```text
                    +------------------------+
                    |  Existe objetivo       |
                    |  legitimo?             |
                    +-----------+------------+
                                |
                          nao   |   sim
                        +-------+-------+
                        |               |
                    [PARE]     +----------------------+
                               | Ha autorizacao/base  |
                               | legal?               |
                               +----------+-----------+
                                          |
                                    nao   |   sim
                                  +-------+-------+
                                  |               |
                              [PARE]     +----------------------+
                                         | Dado e necessario e  |
                                         | proporcional?        |
                                         +----------+-----------+
                                                    |
                                              nao   |   sim
                                            +-------+-------+
                                            |               |
                                        [REDUZA]  +----------------------+
                                                  | Risco de dano e      |
                                                  | aceitavel/mitigado?  |
                                                  +----------+-----------+
                                                             |
                                                       nao   |   sim
                                                     +-------+-------+
                                                     |               |
                                                 [PARE]      [COLETE,
                                                             DOCUMENTE,
                                                             PROTEJA]
```

---

## 3. Publico-alvo

Este manual foi escrito para profissionais que precisam usar OSINT com responsabilidade tecnica.

### 3.1 Para quem este livro e util

- **Analistas de SOC/Blue Team**: mapear exposicao externa, identificar vazamentos e enriquecer alertas.
- **Threat Intelligence Analysts**: coletar indicadores, contexto e infraestrutura de ameacas.
- **Respondedores de incidente**: pivotar em dominios, hashes, usernames e artefatos publicos.
- **Red Team/Pentest (autorizado)**: reconhecer superficie exposta antes de testes autorizados.
- **Jornalistas e verificadores**: confirmar origem de imagens, videos e afirmacoes publicas.
- **Times de fraude e risco**: avaliar sinais publicos em investigacoes autorizadas.
- **Profissionais de privacidade/compliance**: descobrir exposicao indevida de dados.
- **Gestores e lideres tecnicos**: criar politica e processo de OSINT seguro.

### 3.2 O que cada perfil deve priorizar

| Perfil | Capitulos prioritarios | Objetivo |
|---|---|---|
| Iniciante | 00-05, 08, 16 | Aprender base, metodo e coleta segura |
| Blue Team | 01-07, 11-12, 14-17 | Reduzir exposicao e melhorar deteccao |
| Threat Intel | 01-07, 09-15, 17 | Coletar, correlacionar e reportar indicadores |
| Jornalismo/verificacao | 01-02, 05, 08, 10-11, 15-16 | Verificar fatos com rastreabilidade |
| Gestao/compliance | 00-03, 16-17 | Definir politica, limites e governanca |

---

## 4. Pre-requisitos

Voce nao precisa ser especialista para comecar, mas alguns conhecimentos tornam o aprendizado mais rapido.

| Conhecimento | Nivel recomendado | Onde aparece |
|---|---|---|
| Linha de comando Linux | Basico | Coleta, automacao, parsing |
| Redes (IP, DNS, HTTP) | Basico a intermediario | Capitulos 05-07, 12 |
| HTTP/HTTPS e web | Basico | Capitulos 05-08, 11 |
| Python | Basico | Automacao e correlacao |
| Git | Basico | Evidencias, codigo, versionamento |
| Fundamentos de seguranca | Basico | Todo o livro |

### 4.1 Conhecimento opcional, mas util

- SQL basico para normalizar dados coletados.
- JSON/CSV para manipular resultados.
- Regex para extracao de padroes.
- Noções de fotografia/mapas para GEOINT.
- Leitura de logs e indicadores tecnicos.

### 4.2 Mentalidade necessaria

Mais importante que ferramenta e a mentalidade:

- **Ceticismo**: toda informacao precisa de contexto.
- **Rastreabilidade**: se nao esta documentado, nao e reproduzivel.
- **Humildade**: correlacao nao e prova.
- **Responsabilidade**: impacto importa mais que curiosidade.

---

## 5. Como usar este manual

Este e um manual de referencia e de trilha. Voce pode ler em ordem ou por objetivo.

### 5.1 Leitura sequencial

A ordem dos capitulos foi desenhada para construir capacidade com seguranca:

1. Fundamentos e etica.
2. Metodo e planejamento.
3. OPSEC e laboratorio.
4. Coleta por tipo de fonte.
5. Automacao e correlacao.
6. Relatorio, compliance e defesa.

### 5.2 Leitura por missao

Exemplos de missoes legitimas:

#### Missao A: avaliar exposicao externa da propria empresa

```text
Objetivo: identificar ativos e informacoes publicas expostas sem autorizacao.
Capitulos: 01, 02, 04, 06, 07, 11, 12, 16, 17
Entregavel: relatorio de exposicao com priorizacao e remediacao.
```

#### Missao B: verificar autenticidade de imagem viral

```text
Objetivo: confirmar origem, contexto e possivel manipulacao.
Capitulos: 01, 02, 08, 10, 15, 16
Entregavel: relatorio de verificacao com nivel de confianca.
```

#### Missao C: enriquecer IOC em resposta a incidente

```text
Objetivo: pivotar a partir de dominio/hash/email observado em incidente autorizado.
Capitulos: 01, 02, 03, 04, 06, 09, 12, 14, 15, 16
Entregavel: pacote de inteligencia com evidencias e TTL.
```

### 5.3 Niveis de dificuldade

| Nivel | Caracteristica | Esperado do leitor |
|---|---|---|
| Basico | Conceitos, coleta manual, verificacao simples | Seguir checklists e registrar fontes |
| Intermediario | Correlacao, automacao leve, multiplas fontes | Criar scripts simples e validar dados |
| Avancado | Pipelines, grafos, escala, casos complexos | Projetar processo reproduzivel e auditavel |

---

## 6. Ambiente de laboratorio

OSINT lida com conteudo publico, mas o ambiente do investigador ainda precisa ser controlado. Voce pode abrir sites maliciosos, baixar arquivos com metadados perigosos, executar scripts com erros ou contaminar sua maquina pessoal.

### 6.1 Principios do laboratorio

- **Isolamento**: separar ambiente de investigacao do ambiente pessoal.
- **Reprodutibilidade**: conseguir repetir a coleta.
- **Registro**: logs de comandos, URLs, horarios e hashes.
- **Minimo privilegio**: nao usar conta pessoal/admin para tudo.
- **Higiene**: limpar artefatos temporarios conforme politica.

### 6.2 Arquitetura recomendada

```text
+--------------------------------------------------------------+
| Host fisico (pessoal/corporativo)                            |
|  - sem dados sensiveis da investigacao                       |
|  - disco criptografado                                       |
+------------------------------+-------------------------------+
                               |
                               v
+--------------------------------------------------------------+
| Hypervisor (VirtualBox/KVM/VMware)                           |
+------------------------------+-------------------------------+
                               |
                 +-------------+-------------+
                 |                           |
                 v                           v
+---------------------------+   +-----------------------------+
| VM OSINT                  |   | VM utilitaria               |
| - navegador hardened      |   | - Python, jq, exiftool      |
| - ferramentas de coleta   |   | - parsing/correlacao        |
| - sem contas pessoais     |   | - snapshots                  |
+---------------------------+   +-----------------------------+
                 |                           |
                 +-------------+-------------+
                               |
                               v
+--------------------------------------------------------------+
| Storage de evidencias (criptografado)                        |
| - notas, capturas, hashes, exports                           |
| - controle de acesso                                         |
+--------------------------------------------------------------+
```

### 6.3 Setup minimo (exemplo)

Os comandos abaixo sao exemplos de setup em uma VM Linux para laboratorio. Ajuste conforme sua distro e politica interna.

```bash
# Example: update base system
sudo apt update && sudo apt upgrade -y

# Example: basic OSINT and analysis packages
sudo apt install -y \
  git curl wget jq python3 python3-venv python3-pip \
  whois dnsutils nmap exiftool torbrowser-launcher \
  ripgrep fd-find

# Example: create isolated workspace
mkdir -p ~/osint-lab/{cases,tools,notes,exports,tmp}
chmod 700 ~/osint-lab/cases ~/osint-lab/notes ~/osint-lab/exports
```

### 6.4 Estrutura de caso

```bash
# Example: create case structure
case_id="CASE-2026-001"
mkdir -p ~/osint-lab/cases/$case_id/{evidence,logs,notes,reports,screenshots,exports}

cat > ~/osint-lab/cases/$case_id/notes/README.md <<'EOF'
# Case Notes

- Objective:
- Authorization:
- Scope:
- Start date:
- Analyst:
- Restrictions:
EOF
```

### 6.5 Registro basico de coleta

```bash
# Example: log command output with timestamp
log_file=~/osint-lab/cases/CASE-2026-001/logs/collection.log
{
  echo "===== $(date -Iseconds) ====="
  echo "command: whois example.com"
  whois example.com
} >> "$log_file"
```

### 6.6 Hash de evidencias

```bash
# Example: hash evidence files
cd ~/osint-lab/cases/CASE-2026-001/evidence
sha256sum * > ../logs/evidence.sha256
```

O hash nao prova autenticidade absoluta, mas ajuda a detectar alteracao acidental.

### 6.7 Cuidados com arquivos coletados

Arquivos publicos podem conter payloads maliciosos, macros, exploits ou trackers.

Controles recomendados:

- abrir documentos suspeitos em VM isolada;
- desabilitar macros;
- nao executar binarios coletados;
- analisar metadados antes de abrir em ferramentas ricas;
- usar contas e navegadores sem sessao pessoal.

Exemplo seguro de inspeção de metadados:

```bash
# Example: inspect metadata without opening file in a desktop editor
exiftool sample.pdf
```

Exemplo inseguro:

```bash
# Unsafe example: opening unknown file on personal workstation
xdg-open suspicious.docm
```

No exemplo inseguro, um documento com macro pode executar codigo no contexto do usuario.

---

## 7. Metodologia OSINT usada no livro

Este manual usa um ciclo OSINT adaptado para uso tecnico e defensivo.

### 7.1 Ciclo OSINT

```text
Planejar -> Coletar -> Processar -> Analisar -> Correlacionar -> Reportar -> Defender
   ^                                                                      |
   +----------------------------------------------------------------------+
```

### 7.2 Etapas

| Etapa | Pergunta principal | Saida esperada |
|---|---|---|
| Planejar | O que preciso saber e por que? | Escopo, PIRs, perguntas, limites |
| Coletar | Onde a informacao publica existe? | Dados brutos com fonte e timestamp |
| Processar | Como normalizar e preservar? | Dados limpos, hashes, logs |
| Analisar | O que os dados significam? | Achados e hipoteses |
| Correlacionar | O que se conecta com confianca? | Grafo/timeline com evidencias |
| Reportar | Como comunicar com responsabilidade? | Relatorio acionavel |
| Defender | Como reduzir exposicao recorrente? | Controles e recomendacoes |

### 7.3 PIRs (Priority Intelligence Requirements)

PIRs sao perguntas que orientam a coleta. Sem PIR, OSINT vira hoarding de dados.

Exemplo:

```text
PIR-1: Quais dominios e subdominios publicos pertencem a organizacao X?
PIR-2: Existem credenciais ou documentos sensiveis expostos publicamente?
PIR-3: Ha perfis falsos usando a marca X?
PIR-4: Quais evidencias suportam cada achado e qual a confianca?
```

### 7.4 Matriz de confianca

| Nivel | Significado | Exemplo |
|---|---|---|
| Alta | Confirmado por multiplas fontes independentes | Dominio no WHOIS + certificado + asset oficial |
| Media | Fonte confiavel, sem confirmacao independente | Perfil oficial listado no site, sem segundo vinculo |
| Baixa | Indicio fraco ou ambíguo | Username igual em plataforma sem prova de titularidade |
| Nao confirmada | Hipotese inicial | Possivel conta relacionada por foto semelhante |

Nunca promova um indicio para fato sem evidencia.

---

## 8. Modelo de notas e evidencias

Documentacao e parte do trabalho OSINT. Um achado sem fonte nao e inteligencia; e boato.

### 8.1 Template de evidencia

```yaml
evidence_id: EV-2026-0001
case_id: CASE-2026-001
collected_at: "2026-12-18T10:15:00Z"
collector: "analyst-name"
source_type: "public-web"
source_url: "https://example.com/about"
title: "Company about page"
description: "Public page listing official domains and social profiles."
method: "manual browser collection"
hash_sha256: "replace-with-hash"
confidence: "high"
pii_present: false
legal_basis: "authorized defensive assessment"
notes: "Captured screenshot and HTML copy."
```

### 8.2 Template de achado

```yaml
finding_id: FIND-2026-0001
case_id: CASE-2026-001
summary: "Public PDF exposes internal email addresses."
severity: "medium"
confidence: "high"
evidence:
  - EV-2026-0003
  - EV-2026-0004
impact: "Increases phishing and social engineering risk."
recommendation: "Remove document, redact metadata, rotate exposed contacts/process."
```

### 8.3 Cadeia de custodia minima

Mesmo em investigacoes nao forenses, mantenha rastreabilidade:

```text
Quem coletou -> Quando coletou -> Onde estava -> Como coletou -> Hash -> Onde armazenou -> Quem acessou
```

### 8.4 O que registrar sempre

- URL ou local da fonte;
- data/hora com timezone;
- metodo de coleta;
- query usada;
- capturas/exports relevantes;
- hash do artefato;
- observacoes de incerteza.

---

## 9. Seguranca operacional do investigador (visao geral)

OPSEC e o capitulo 03, mas o minimo precisa aparecer aqui.

### 9.1 Riscos comuns

| Risco | Exemplo | Mitigacao |
|---|---|---|
| Contaminacao de identidade | Usar navegador pessoal logado | VM/perfil dedicado |
| Vazamento de IP/rede | Coletar de rede residencial sem criterio | VPN corporativa/aprovada, politica clara |
| Download malicioso | Baixar arquivo suspeito | VM isolada, sem execucao |
| Viés de confirmacao | Buscar so o que confirma hipotese | PIRs e checklist de verificacao |
| Exposicao de dados coletados | Compartilhar pasta sem controle | Criptografia e acesso minimo |

### 9.2 Separacao de identidades

Nao misture:

- conta pessoal;
- conta corporativa;
- conta de investigacao autorizada;
- navegador de uso diario.

Essa separacao reduz risco de atribuicao acidental e de vazamento.

### 9.3 Uso de automacao com responsabilidade

Automacao e util, mas pode violar termos, sobrecarregar servicos ou coletar dados em excesso.

Checklist antes de automatizar:

```text
[ ] Tenho autorizacao para o alvo/escopo?
[ ] O volume de requisicoes e razoavel?
[ ] Existe API oficial para essa finalidade?
[ ] Estou respeitando rate limits e robots/policies aplicaveis?
[ ] Vou armazenar apenas o necessario?
[ ] Tenho log e mecanismo de parada?
```

---

## 10. Formato dos capitulos

Cada capitulo segue uma estrutura previsivel para facilitar estudo e consulta.

### 10.1 Estrutura padrao

1. **Objetivos de aprendizado** — o que voce sabera fazer.
2. **Contexto e importancia** — por que o tema importa.
3. **Fundamentos** — conceitos e modelo mental.
4. **Tecnicas e ferramentas** — uso pratico e responsavel.
5. **Exemplos seguros e inseguros** — certo/errado.
6. **Casos publicos** — o que aconteceu no mundo real.
7. **Checklists** — validacao operacional.
8. **Exercicios** — pratica guiada.
9. **Referencias** — fontes para aprofundamento.

### 10.2 Convencoes de comandos

Comandos shell e trechos de codigo usam blocos Markdown:

```bash
# Example: safe command pattern
whois example.com
```

```python
# Example: Python snippet
result = {"source": "example.com", "confidence": "high"}
print(result)
```

Regras de seguranca para exemplos:

- alvos reais so quando forem dominios publicos de exemplo/documentacao;
- nenhuma credencial real;
- nenhum payload de invasao;
- nenhum passo de bypass de autenticacao;
- scripts de coleta devem incluir limite e logging.

### 10.3 Convencoes de linguagem

- Texto explicativo em portugues.
- Identificadores de codigo em ingles.
- Nomes de arquivos e comandos conforme ferramenta original.
- Termos tecnicos comuns podem permanecer em ingles quando nao houver ganho em traduzir (ex.: pivoting, timeline, fingerprint).

---

## 11. Glossario essencial

| Termo | Definicao |
|---|---|
| OSINT | Inteligencia produzida a partir de fontes abertas e publicamente disponiveis |
| SOCMINT | OSINT aplicada a redes sociais e plataformas sociais |
| GEOINT | Inteligencia geoespacial/geografica |
| IMINT | Inteligencia baseada em imagens |
| HUMINT | Inteligencia baseada em fontes humanas (fora do foco principal deste livro) |
| PIR | Priority Intelligence Requirement, pergunta prioritaria de inteligencia |
| Pivoting | Uso de um dado conhecido para encontrar novos dados relacionados |
| Indicator | Indicador observavel (dominio, IP, hash, username, URL) |
| IOC | Indicator of Compromise |
| TTP | Tactics, Techniques and Procedures |
| OPSEC | Operational Security, protecao das atividades do investigador |
| Attribution | Atribuicao de autoria/controle; requer alto nivel de evidencia |
| Confidence | Nivel de confianca no achado |
| False positive | Falso positivo, associacao incorreta |
| Chain of custody | Cadeia de custodia, trilha de controle da evidencia |
| Metadata | Dados sobre dados (ex.: autor, data, GPS, software) |
| Passive collection | Coleta sem interacao direta intrusiva com o alvo |
| Active collection | Coleta com interacao direta; pode exigir autorizacao especifica |

### 11.1 OSINT nao e apenas "Google"

Buscar no Google e uma parte pequena. OSINT profissional envolve:

- formular perguntas;
- coletar de multiplas fontes;
- preservar evidencias;
- normalizar dados;
- resolver entidades;
- avaliar confianca;
- comunicar risco;
- proteger privacidade.

---

## 12. Casos publicos e licoes

Casos publicos ajudam a entender valor e risco de OSINT.

### 12.1 Bellingcat e verificacao de eventos publicos

Organizacoes de jornalismo investigativo mostraram como imagens publicas, mapas, sombras, horarios e posts podem ser correlacionados para verificar eventos. A licao principal: verificacao exige metodo, nao apenas "achismo".

Licoes:

- use multiplas fontes independentes;
- registre timestamps e contexto;
- evite conclusoes alem da evidencia.

### 12.2 Exposicao de dados por indexacao

Diversos incidentes ocorreram por armazenamento mal configurado, documentos indexados ou paineis expostos. Muitas vezes nao houve "hack sofisticado": bastou uma busca bem formulada para encontrar o que nao deveria estar publico.

Licoes:

- configuracao incorreta e risco real;
- OSINT defensivo encontra exposicao antes do atacante;
- achar dado exposto nao autoriza usar ou divulgar de forma irresponsavel.

### 12.3 Metadados em documentos

Documentos publicos frequentemente carregam metadados: nome de usuario, software, caminho interno, timezone, versao. Isso pode parecer pequeno, mas ajuda atacantes em engenharia social.

Licoes:

- sanitize arquivos antes de publicar;
- trate metadados como parte da superficie de ataque;
- inclua revisao de metadados no processo editorial.

### 12.4 Reuso de usernames

Pessoas e grupos costumam reutilizar usernames em plataformas diferentes. Isso pode permitir correlacao legitima, mas tambem gera falsos positivos.

Licoes:

- username igual nao prova identidade;
- use sinais adicionais (links cruzados, bio, horarios, artefatos);
- documente incerteza.

---

## 13. Checklist de inicio rapido

Use este checklist antes do primeiro capitulo pratico.

### 13.1 Checklist de prontidao

```text
[ ] Entendi objetivo e limites eticos do caso
[ ] Tenho autorizacao/base legal quando necessario
[ ] Defini PIRs e escopo
[ ] Preparei VM/ambiente isolado
[ ] Criei estrutura de caso
[ ] Configurei log de coleta
[ ] Defini politica de armazenamento e retencao
[ ] Sei classificar nivel de confianca
[ ] Sei quando parar
```

### 13.2 Checklist de qualidade de evidencia

```text
[ ] Fonte registrada (URL/local)
[ ] Data/hora registrada
[ ] Metodo registrado
[ ] Hash gerado (quando aplicavel)
[ ] Contexto preservado
[ ] Confianca avaliada
[ ] Dados pessoais minimizados
[ ] Acesso restrito
```

### 13.3 Checklist de risco

```text
[ ] A coleta pode expor alguem a dano?
[ ] Estou coletando dado sensivel sem necessidade?
[ ] Existe alternativa menos invasiva?
[ ] O report pode ser mal usado?
[ ] Preciso anonimizar/mascarar antes de compartilhar?
```

---

## 14. Template de plano de coleta

```markdown
# OSINT Collection Plan

## Case
- Case ID:
- Owner:
- Date:
- Authorization:

## Objective
- What question must be answered?

## Scope
- In scope:
- Out of scope:

## PIRs
- PIR-1:
- PIR-2:
- PIR-3:

## Sources
- Source:
- Access method:
- Expected value:
- Risk:

## Constraints
- Legal:
- Privacy:
- Time:
- Budget:

## Outputs
- Report format:
- Evidence format:
- Confidence model:
```

---

## 15. Exemplo de fluxo seguro de trabalho

```bash
# Example: safe OSINT workflow skeleton
CASE_ID="CASE-2026-001"
BASE="$HOME/osint-lab/cases/$CASE_ID"

mkdir -p "$BASE"/{evidence,logs,notes,reports,screenshots,exports}

# 1) Record objective
cat > "$BASE/notes/objective.txt" <<'EOF'
Objective: Assess public exposure of example.org domains.
Authorization: Internal security assessment ticket #123.
EOF

# 2) Collect with logging
{
  echo "===== $(date -Iseconds) whois example.org ====="
  whois example.org
} >> "$BASE/logs/collection.log"

# 3) Preserve evidence hash
sha256sum "$BASE/logs/collection.log" > "$BASE/logs/collection.log.sha256"
```

Fluxo inseguro equivalente:

```bash
# Unsafe example: ad-hoc collection without scope or evidence control
whois example.org > /tmp/out.txt
curl https://example.org > /tmp/site.html
# no case id, no authorization note, no hash, no retention policy
```

O problema do fluxo inseguro nao e o comando em si; e a ausencia de controle.

---

## 16. Exercicios

1. Crie uma estrutura de caso local para um cenario ficticio autorizado.
2. Escreva 3 PIRs para uma avaliacao de exposicao de marca.
3. Defina uma matriz de confianca com exemplos.
4. Monte um checklist de coleta para um caso de verificacao de imagem.
5. Identifique riscos legais/eticos em um cenario de monitoramento de perfil publico.

### 16.1 Criterios de avaliacao dos exercicios

- O objetivo esta claro?
- O escopo esta limitado?
- A necessidade de autorizacao foi considerada?
- A coleta proposta e proporcional?
- Existe plano de registro de evidencias?
- O resultado separa fato, indicio e hipotese?

---

## 17. Referencias

- NIST, Open Source Intelligence (OSINT) and related guidance.
- FIRST, Traffic Light Protocol (TLP).
- OWASP, OSINT and threat intelligence resources.
- ENISA, privacy and data protection guidance.
- GDPR and LGPD official texts.
- Bellingcat, verification guides and public case studies.
- CISA, guidance for reducing information exposure.

As referencias completas e atualizadas por tema aparecem nos capitulos correspondentes.

---

## 18. Nota final do prefacio

OSINT e uma disciplina de evidencia. O valor de um analista nao esta em "achar tudo", mas em encontrar o que importa, provar com cuidado, proteger pessoas e produzir decisoes melhores.

Nos proximos capitulos, vamos construir essa habilidade passo a passo: do conceito basico ao pipeline avancado, sempre com etica operacional.