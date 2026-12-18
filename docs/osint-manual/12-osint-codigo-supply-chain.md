---
layout: default
title: "12-osint-codigo-supply-chain"
---

# Capitulo 12 — OSINT para Codigo e Supply Chain

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Tratar repositorios publicos como fonte aberta de contexto tecnico, com limites claros.
- Encontrar codigo e segredos expostos em ativos proprios sem usar credenciais vazadas.
- Aplicar deteccao de segredos de forma defensiva com redacao de saida.
- Diferenciar falso positivo de exposicao real em documentacao, testes e fixtures.
- Consultar metadados publicos de pacotes em registros abertos.
- Gerar e ler uma SBOM para inventariar dependencias diretas e transitivas.
- Avaliar licencas, forks e sinais de mudanca de mantenedor.
- Explicar riscos de cadeia de suprimentos sem ensinar exploracao.
- Priorizar remediacao com base em contexto, nao apenas em severidade generica.
- Manter cadeia de custodia e registrar cada achado com confianca explicita.

---

## 12.1 Contexto e importancia

Codigo publico e uma das fontes abertas mais ricas. Ele revela linguagens, bibliotecas, versoes, configurações, nomes de serviços e, infelizmente, segredos. Ao mesmo tempo, a cadeia de suprimentos de software transforma uma dependencia pequena em componente de muitos produtos.

OSINT defensivo nesse tema responde perguntas como:

```text
- O que a organizacao publicou em repositorios publicos?
- Existe segredo exposto em historico de commits?
- Quais pacotes publicos usam nosso nome ou marca?
- Quais dependencias estao desatualizadas ou sem manutencao?
- Qual e a composicao real do software que consumimos?
```

### 12.1.1 Codigo como fonte aberta

```text
Fonte aberta:

- repositorio publico de codigo;
- documentacao publica e README;
- releases e tags publicadas;
- issues e pull requests publicos;
- arquivos de configuracao versionados;
- manifestos e lockfiles publicos;
- metadados de pacotes em registro publico;
- SBOM publicada.

Nao e fonte aberta:

- repositorio privado acessado com credencial de terceiro;
- token vazado usado para "conferir" escopo;
- area interna obtida por exploracao;
- mensagem privada de mantenedor sem autorizacao.
```

### 12.1.2 O que e risco de cadeia de suprimentos

Cadeia de suprimentos de software e o conjunto de etapas entre o desenvolvedor que escreve o codigo e o sistema que o executa. Cada etapa introduz confianca.

```text
Autor -> Repositorio -> Build -> Registro de pacotes -> Download -> Integracao -> Execucao
  |          |           |            |                   |          |           |
  +----------+-----------+------------+-------------------+----------+-----------+
       cada ponto pode introduzir mudanca nao intencional ou maliciosa
```

O objetivo defensivo e **reduzir superficie e aumentar visibilidade**: saber o que se usa, de onde vem, como foi verificado e o que fazer quando algo muda.

### 12.1.3 Fontes de codigo e valor

| Fonte | Valor | Risco principal | Controle |
|---|---|---|---|
| Repositorio publico proprio | Alto | Segredo em historico | Scan local e rotacao |
| Repositorio de terceiro | Medio | Codigo malicioso/licenca | Leitura sem execucao |
| Registro de pacotes | Alto | Pacote falso/typosquat | Verificar editor e metadados |
| Lockfile publico | Alto | Versoes expostas | Revisar antes de usar |
| SBOM publica | Alto | Desatualizacao | Comparar com build real |
| Issues publicas | Medio | Dados pessoais em relatos | Nao amplificar |
| Documentacao | Medio | Exemplo com segredo real | Sanitizar exemplos |

---

## 12.2 Repositorios publicos como fonte OSINT

### 12.2.1 O que observar

```text
Dados uteis em repositorio publico:
- nome e descricao do projeto;
- linguagens e frameworks declarados;
- manifestos (package.json, pyproject.toml, go.mod, pom.xml, requirements.txt);
- lockfiles (package-lock.json, poetry.lock, go.sum, yarn.lock);
- arquivos de CI/CD versionados;
- Dockerfiles e composicoes de container;
- README, CHANGELOG e notas de release;
- tags e releases publicadas;
- historico de commits (datas e autores publicos).
```

Na observacao de terceiros, mantenha-se em leitura. Nao abra issue, nao envie mensagem e nao tente autenticar.

### 12.2.2 Trabalhando com copia local autorizada

```bash
# Example: clone only a repository you own or are authorized to assess
git clone https://example.invalid/owned-project.git /tmp/osint-lab/owned-project
```

```bash
# Example: record the exact commit being analyzed
cd /tmp/osint-lab/owned-project
git rev-parse HEAD | tee ../logs/analyzed-commit.txt
```

```bash
# Example: search the working tree for configuration filenames
find . -maxdepth 3 -type f \
  \( -name '.env.example' -o -name 'docker-compose.yml' -o -name 'Dockerfile' \) -print
```

### 12.2.3 Buscas no historico

```bash
# Example: find commits that added or removed a marker string
git log --all --oneline -S'API_KEY' -- . | head -n 30
```

```bash
# Example: search tracked files for placeholder-style markers
git grep -n -I -E '(API_KEY|SECRET_KEY|ACCESS_TOKEN|PRIVATE_KEY)' -- . | head -n 50
```

```bash
# Example: list commits touching CI configuration
git log --oneline -- .github/workflows | head -n 20
```

Essas buscas localizam **marcadores**, nao provam que existe segredo valido. O passo seguinte e validar com ferramenta de deteccao e redacao.

### 12.2.4 Limites de coleta

```text
Permitido:
- clonar repositorio publico em VM isolada;
- ler arquivos versionados;
- consultar metadados publicos de commits e tags;
- registrar URLs e hashes.

Nao permitido:
- usar token encontrado para clonar repositorio privado;
- tentar login em plataforma com credencial de terceiro;
- abrir area de administrador "so para ver";
- executar codigo desconhecido fora de VM isolada;
- publicar copia de codigo de terceiro sem respeitar licenca.
```

### 12.2.5 Tabela de artefatos e interpretacao

| Artefato | O que sugere | O que nao prova |
|---|---|---|
| `Dockerfile` | Forma de build | Que o container esta em producao |
| Workflow de CI | Etapas automaticas | Que os segredos estao protegidos |
| `.env.example` | Variaveis esperadas | Que valores reais estao no repositorio |
| Lockfile | Versoes resolvidas | Que a aplicacao usa todas |
| Tag de release | Versao publicada | Que a versao e segura |
| Commit antigo | Mudanca historica | Que a mudanca ainda existe |

---

## 12.3 Codigo exposto e deteccao de segredos

### 12.3.1 Categorias de segredo

| Categoria | Exemplo generico | Impacto se valido | Acao correta |
|---|---|---|---|
| Chave de API | `<REDACTED>` | Acesso a servico | Revogar e rotacionar |
| Token de acesso | `<REDACTED>` | Acesso a repositorio/sistema | Revogar e invalidar sessoes |
| String de conexao | `<REDACTED>` | Acesso a banco | Rotacionar senha e revisar acesso |
| Chave privada | `<REDACTED>` | Assinatura/autenticacao | Gerar nova chave e substituir |
| Segredo de CI | `<REDACTED>` | Acesso a pipeline | Rotacionar e revisar permissões |

Nenhum exemplo acima contem valor real. Nao tente usar, decodificar ou "testar" qualquer valor encontrado.

### 12.3.2 Deteccao com gitleaks

Use scan local, com redacao da saida e relatorio em arquivo restrito.

```bash
# Example: scan git history of an authorized repository with redacted output
gitleaks git /tmp/osint-lab/owned-project \
  --redact \
  --report-format json \
  --report-path /tmp/osint-lab/reports/gitleaks-owned.json
```

```bash
# Example: scan current files only (no git history)
gitleaks dir /tmp/osint-lab/owned-project \
  --redact \
  --report-format json \
  --report-path /tmp/osint-lab/reports/gitleaks-dir.json
```

```bash
# Example: inspect only non-redacted metadata fields from the report
jq '[.[] | {rule: .RuleID, file: .File, commit: .Commit, date: .Date}]' \
  /tmp/osint-lab/reports/gitleaks-owned.json
```

Notas sobre o uso:

```text
- --redact evita que o valor do segredo apareca em log/relatorio;
- comandos antigos "detect"/"protect" estao obsoletos; use git, dir ou stdin;
- uma finding e uma pista: confirme com o dono do sistema;
- nunca cole o valor encontrado em chat, ticket amplo ou documento publico;
- se o segredo for valido, trate como incidente e rotacione.
```

### 12.3.3 Padroes simples com grep

```bash
# Example: list likely configuration keys without printing values
git grep -n -I -E 'API_KEY|SECRET|TOKEN|PASSWORD' -- '*.yml' '*.yaml' '*.json' '*.env*' \
  | sed -E 's/(=|:)[^ ]+/\1<REDACTED>/' | head -n 40
```

```bash
# Example: count files containing a private-key header marker
git grep -l -I -E 'BEGIN [A-Z ]*PRIVATE KEY' -- . | head -n 20
```

O sed no exemplo apenas mascara a saida para tela. Ele nao remove o segredo do arquivo original. A remediacao real e remover do codigo e **rotacionar** a credencial.

### 12.3.4 Falsos positivos comuns

| Situacao | Por que dispara | Como resolver |
|---|---|---|
| `.env.example` com placeholder | Nome de variavel | Confirmar que valor e ficticio |
| Testes com fixture | Chave sintetica | Marcar como excecao documentada |
| Documentacao com exemplo | Padrao reconhecivel | Substituir por placeholder claro |
| Hash de senha em seed | Parece segredo | Confirmar uso autorizado |
| Token revogado antigo | Historico | Registrar como remediado |
| String em idioma natural | Padrao aleatorio | Revisar manualmente |

```text
Regra: classificar como "falso positivo" exige evidencia.
Nao marque como falso positivo apenas para limpar o relatorio.
```

### 12.3.5 Regra de ouro da resposta

```text
NAO usar a credencial encontrada.
NAO testar login com ela.
NAO tentar "validar" chamando a API.
NAO compartilhar o valor em canal amplo.

SIM revogar/rotacionar.
SIM invalidar sessoes associadas.
SIM remover do codigo e do historico quando apropriado.
SIM reportar ao responsavel pelo sistema e registrar o incidente.
```

### 12.3.6 Matriz de resposta por achado

| Achado | Confirmacao necessaria | Acao prioritaria | Prazo sugerido |
|---|---|---|---|
| Chave de API em commit publico | Dono do servico confirma | Revogar e gerar nova | Imediato |
| Token em `.env` versionado | Verificar se e ambiente real | Rotacionar e limpar history | Imediato |
| Chave privada em fixture | Revisar uso | Substituir por chave de teste | Curto |
| Segredo em documento de exemplo | Revisar valor | Editar e republicar | Curto |
| Padrao suspeito sem valor | Confirmar com regra | Documentar e monitorar | Planejado |

---

## 12.4 Pacotes e registros publicos

### 12.4.1 Metadados publicos uteis

Em registros publicos, observe apenas o que esta exposto:

```text
- nome do pacote e versoes publicadas;
- datas de publicacao;
- mantenedores declarados publicamente;
- repositorio de origem informado;
- licenca declarada;
- dependencias e requisitos;
- numero de downloads (quando publico);
- avisos de seguranca publicados pelo registro.
```

### 12.4.2 Consulta passiva a API publica

```bash
# Example: fetch public package metadata from an official registry API
curl -sS "https://registry.npmjs.org/example-package" \
  | jq '{name, "dist-tags": .["dist-tags"], versions_count: (.versions | length)}'
```

```bash
# Example: list declared repository and license from public metadata
curl -sS "https://registry.npmjs.org/example-package/latest" \
  | jq '{name, version, license, repository}'
```

Substitua `example-package` por pacote de dominio proprio ou por pacote publico de documentacao. Respeite limites de taxa e nao consulte endpoints internos.

### 12.4.3 Sinais de risco em pacotes

| Sinal | Interpretacao possivel | Acao defensiva |
|---|---|---|
| Nome muito similar a pacote popular | Confusao/typosquatting | Verificar editor e URL oficial |
| Conta de publicacao recente | Mudanca de mantenedor | Revisar diff e reputacao |
| Salto grande de versao | Mudanca relevante | Ler changelog e diff |
| Script de instalacao incomum | Codigo executado no install | Revisar antes de atualizar |
| Binario sem fonte correspondente | Falta de rastreabilidade | Exigir SBOM/proveniencia |
| Licenca ausente | Risco legal | Evitar ate esclarecer |
| Versao antiga sem correcoes | Abandono | Planejar substituicao |

```text
Importante: sinal de risco nao e prova de malicia.
Muitos projetos legitimos tem publicacao recente ou mudanca de mantenedor.
Decisoes devem combinar multiplos sinais e contexto.
```

### 12.4.4 O que nao fazer com pacotes

```text
- nao baixar e executar pacote suspeito em maquina pessoal;
- nao instalar "para testar" versao possivelmente maliciosa;
- nao publicar acusacao sem evidencia;
- nao usar contas de terceiros para consultar area restrita;
- nao replicar codigo de pacote sem observar licenca.
```

---

## 12.5 SBOM (Software Bill of Materials)

### 12.5.1 Conceito

SBOM e uma lista estruturada dos componentes que compoem um software. Formatos comuns incluem CycloneDX e SPDX. Ela permite responder "o que ha dentro deste build?" sem abrir cada binario.

Campos uteis:

| Campo | Significado | Uso |
|---|---|---|
| `name` | Nome do componente | Identificacao |
| `version` | Versao exata | Correspondencia com avisos |
| `purl` | Package URL | Identificador normalizado |
| `bom-ref` | Referencia interna | Relacoes entre componentes |
| `hashes` | SHA-256/outras | Integridade do artefato |
| `licenses` | Licenca declarada | Compliance |
| `dependencies` | Relacoes | Grafo de dependencias |
| `supplier` / `author` | Origem declarada | Rastreabilidade |

### 12.5.2 Geracao local

```bash
# Example: generate a CycloneDX SBOM for an authorized local project
cd /tmp/osint-lab/owned-project
cdxgen -o /tmp/osint-lab/reports/bom.json .
```

```bash
# Example: count components and list a few names
jq '{component_count: (.components | length), sample: [.components[0:5][] | {name, version}]}' \
  /tmp/osint-lab/reports/bom.json
```

```bash
# Example: list components with declared licenses
jq -r '.components[] | [.name, .version, ((.licenses // []) | length)] | @tsv' \
  /tmp/osint-lab/reports/bom.json | head -n 30
```

```bash
# Example: hash the SBOM itself for the case log
sha256sum /tmp/osint-lab/reports/bom.json >> /tmp/osint-lab/logs/evidence.sha256
```

### 12.5.3 SBOM como evidencia

```yaml
evidence_id: "EV-2026-0303"
case_id: "CASE-2026-OSINT-030"
collected_at: "2026-12-18T17:00:00Z"
source_type: "local-build"
tool: "cdxgen"
format: "CycloneDX JSON"
component_count: 148
hash_sha256: "replace-with-hash"
confidence: "medium"
notes: "Reflects declared manifests; verify against built artifact."
```

### 12.5.4 Limitacoes

```text
- SBOM pode estar incompleta se o gerador nao reconhecer o ecossistema;
- dependencias dinamicas e codigo gerado em runtime podem faltar;
- versao declarada pode diferir da versao efetivamente executada;
- SBOM e um snapshot, nao um contrato permanente;
- licenca declarada pode divergir do arquivo LICENSE real.
```

Por isso, compare SBOM com lockfiles, artefatos construidos e relatorios de analise.

---

## 12.6 Licencas e compliance

### 12.6.1 Categorias gerais

| Categoria | Caracteristica geral | Cuidado tipico |
|---|---|---|
| Permissiva | Permite uso amplo com atribuicao | Manter avisos e notas |
| Copyleft forte | Exige compartilhar alteracoes em certos casos | Avaliar distribuicao |
| Copyleft fraco | Obrigacoes mais limitadas | Verificar escopo da licenca |
| Dual license | Escolha entre opcoes | Registrar qual opcao foi usada |
| Sem licenca | Uso nao autorizado por padrao | Evitar ate esclarecer |

Este capitulo nao da orientacao juridica. Duvidas de licenca devem ir para juridico/compliance.

### 12.6.2 Onde verificar

```text
- arquivo LICENSE/LICENCE no repositorio;
- cabecalhos de arquivos-fonte;
- campo `license` em manifestos;
- identificadores SPDX em SBOM;
- documentacao de contribuicao;
- notas de terceiros em NOTICE/THIRD_PARTY.
```

```bash
# Example: gather declared license identifiers from an SBOM
jq -r '.components[] | select(.licenses != null) | .licenses[] |
  (.license.id // .license.name // .expression // "unknown")' \
  /tmp/osint-lab/reports/bom.json | sort | uniq -c | sort -nr | head -n 20
```

### 12.6.3 Riscos comuns

| Risco | Sinal | Acao |
|---|---|---|
| Licenca ausente | Sem LICENSE e sem campo declarado | Bloquear ate esclarecer |
| Mudanca de licenca | Release nova com termos diferentes | Revisar antes de atualizar |
| Codigo copiado sem atribuicao | Arquivo sem cabecalho | Verificar origem e creditos |
| Conflito entre licencas | SBOM mostra categorias incompativeis | Acionar juridico |
| Licenca declarada incorreta | Campo divergente do arquivo | Corrigir SBOM e documentar |

---

## 12.7 Forks e continuidade de projeto

### 12.7.1 O que e um fork

Fork e uma copia de repositorio que evolui de forma independente. Forks sao legitimos e comuns. O risco aparece quando a confianca no projeto original e transferida para uma copia sem revisao.

### 12.7.2 Comparacao segura

```bash
# Example: compare two local public repositories without executing code
git -C /tmp/osint-lab/fork-a diff --stat main..main > /tmp/osint-lab/reports/fork-diff-stat.txt
```

```bash
# Example: list recent commits in each repository
git -C /tmp/osint-lab/fork-a log --oneline -n 10
git -C /tmp/osint-lab/fork-b log --oneline -n 10
```

```bash
# Example: compare declared dependencies only
diff -u /tmp/osint-lab/fork-a/package.json /tmp/osint-lab/fork-b/package.json | head -n 80
```

Execute esses comandos em VM isolada, sem instalar dependencias e sem rodar scripts do projeto.

### 12.7.3 Sinais de atencao

| Sinal | Pode indicar | Verificacao |
|---|---|---|
| Mudanca repentina de mantenedor | Transferencia de projeto | Comparar historico e anuncio oficial |
| Commits com strings de rede | Possivel codigo de comunicacao | Revisar diff linha a linha |
| Novo script de instalacao | Etapa adicional de build | Verificar necessidade e origem |
| Dependencias alteradas sem changelog | Mudanca nao documentada | Comparar lockfiles |
| Fork sem licenca | Risco legal | Verificar licenca upstream |
| Fork muito desatualizado | Falta de correcoes | Avaliar manutencao |

```text
Nao execute "para ver o que acontece". Analise estatica e diff bastam para triagem.
Se houver suspeita concreta, acione o canal oficial do projeto e o time de seguranca.
```

### 12.7.4 Matriz de decisao

| Situacao | Decisao prudente |
|---|---|
| Fork oficial anunciado pelo projeto | Adotar apos revisao normal |
| Fork desconhecido com mesmo nome | Evitar ate confirmar origem |
| Mudanca de mantenedor sem explicacao | Pausar atualizacao e revisar |
| Fork com menos dependencias e sem licenca | Bloquear por risco legal |
| Fork interno autorizado | Tratar como codigo proprio e aplicar controles |

---

## 12.8 Risco de cadeia de suprimentos: visao defensiva

### 12.8.1 Mapa de confianca

```text
[ ] Codigo fonte: de quem e? licenca clara?
[ ] Repositorio: quem pode publicar? historico coerente?
[ ] Build: artefato reproduzivel? segredos fora do codigo?
[ ] Registro: pacote publicado pelo editor correto?
[ ] Download: versao fixada? hash conferido?
[ ] Integracao: SBOM conferida? avisos revisados?
[ ] Execucao: menor privilegio? permissões revisadas?
```

### 12.8.2 Controles recomendados

| Controle | Beneficio | Limite |
|---|---|---|
| Lockfile e pinning | Reduz mudanca silenciosa | Precisa atualizacao disciplinada |
| Hash de artefato | Detecta alteracao | Nao prova origem |
| Assinatura/proveniencia | Aumenta confianca na origem | Depende de infraestrutura do editor |
| Revisao de diff | Detecta mudanca suspeita | Exige tempo e atencao |
| Segredos fora do repositorio | Reduz exposicao | Exige gestao de segredos |
| Menor privilegio em CI | Reduz impacto | Exige configuracao correta |
| SBOM por release | Aumenta visibilidade | Pode ficar desatualizada |
| Politica de licencas | Reduz risco legal | Exige decisao juridica |

### 12.8.3 Cenarios de risco (descricao, nao execucao)

```text
Cenario A: pacote popular passa a ter novo mantenedor sem anuncio.
Risco: mudanca de comportamento na proxima versao.
Resposta: pausar atualizacao, revisar diff, conferir fonte oficial.

Cenario B: segredo de CI aparece em log publico de pipeline.
Risco: uso indevido por terceiro.
Resposta: revogar, rotacionar, limpar log, revisar permissões.

Cenario C: dependencia transitiva desatualizada com aviso publico.
Risco: exploracao por terceiro em sistemas que ainda a usam.
Resposta: priorizar atualizacao com base em exposicao real.

Cenario D: fork com nome similar ao projeto oficial.
Risco: confusao de origem.
Resposta: verificar repositorio declarado e documentacao oficial.
```

Nenhum cenario aqui inclui passos de exploracao. O foco e detectar, conter e remediar.

### 12.8.4 Priorizacao

```text
Prioridade alta:
- segredo valido exposto;
- pacote possivelmente falso em uso;
- dependencia com aviso critico em componente exposto.

Prioridade media:
- licenca ausente em componente distribuido;
- mudanca de mantenedor sem confirmacao;
- SBOM incompleta para release relevante.

Prioridade baixa:
- documento de exemplo com placeholder;
- fork desatualizado sem uso conhecido;
- aviso em componente nao incluso no build.
```

---

## 12.9 Avisos publicos de vulnerabilidade

### 12.9.1 Consulta passiva

```bash
# Example: scan an authorized local project against public advisory data
osv-scanner scan source -r /tmp/osint-lab/owned-project
```

```bash
# Example: query a public advisory API for a specific package version (conceptual)
curl -sS -X POST "https://api.osv.dev/v1/query" \
  -H 'Content-Type: application/json' \
  -d '{"package":{"name":"example-package","ecosystem":"npm"},"version":"1.0.0"}' \
  | jq '.vulns // [] | length'
```

Use apenas dados publicos. Nao envie segredos, codigo proprietario ou dados pessoais em consultas externas.

### 12.9.2 Interpretacao

| Campo do aviso | Significado | Cuidado |
|---|---|---|
| ID / CVE | Identificador publico | Pode haver varios IDs |
| Severidade | Estimativa generica | Contexto importa mais |
| Versoes afetadas | Intervalo | Verificar versao real |
| Fix | Versao corrigida | Testar antes de adotar |
| Referencias | Fontes | Conferir origem oficial |

```text
Severidade "critica" em componente nao usado nao e emergencia.
Severidade "media" em componente exposto pode ser prioridade alta.
Avalie exposicao, reachability e impacto antes de agir.
```

### 12.9.3 Sem exploracao

```text
Nao: escrever ou executar prova de conceito contra sistema de terceiro.
Nao: testar exploit "so para confirmar".
Sim: atualizar, substituir, isolar ou compensar com controle.
Sim: documentar decisao e prazo de remediacao.
```

---

## 12.10 Limites eticos e legais

### 12.10.1 Regra de nao uso de segredo

```text
Se voce encontrou uma credencial exposta:
1. nao a use;
2. nao a compartilhe;
3. nao a valide contra servico algum;
4. revogue/rotacione via canal autorizado;
5. registre o incidente com redacao;
6. reporte ao responsavel pelo sistema.
```

Essa regra e absoluta neste manual.

### 12.10.2 Outras fronteiras

| Acao | Status | Motivo |
|---|---|---|
| Ler repositorio publico | Permitido com escopo | Fonte aberta |
| Usar token vazado para clonar privado | Proibido | Acesso indevido |
| Testar senhas em login | Proibido | Credential abuse |
| Instalar pacote suspeito para "ver" | Proibido | Execucao de codigo desconhecido |
| Publicar valor de segredo | Proibido | Amplificacao do dano |
| Reportar ao mantenedor/PSIRT | Recomendado | Divulgacao responsavel |
| Copiar codigo sem licenca | Proibido | Direitos autorais |

### 12.10.3 Direitos autorais e termos

```text
- codigo publico nao e necessariamente livre para qualquer uso;
- leia licenca antes de redistribuir;
- respeite termos de API e limites de taxa;
- nao contorne limites de plataforma;
- registre a fonte de cada trecho copiado para analise.
```

### 12.10.4 Divulgacao responsavel

```text
1. Confirmar o achado com evidencia minima.
2. Nao expor segredo ou dado pessoal no aviso.
3. Usar canal oficial de seguranca do projeto/fornecedor.
4. Definir prazo razoavel conforme politica.
5. Registrar comunicações e decisoes no caso.
6. Evitar detalhes tecnicos que facilitem abuso antes da correcao.
```

---

## 12.11 Cadeia de custodia para codigo

### 12.11.1 O que registrar

```text
- URL do repositorio ou pacote;
- commit/tag exato analisado;
- data/hora da coleta (UTC);
- metodo (clone publico, API publica, SBOM local);
- hash do artefato baixado;
- versao das ferramentas;
- comandos executados;
- transformacoes e redacoes;
- quem acessou o material.
```

### 12.11.2 Template de evidencia de repositorio

```yaml
evidence_id: "EV-2026-0301"
case_id: "CASE-2026-OSINT-030"
collected_at: "2026-12-18T16:00:00Z"
collector: "analyst-name"
source_type: "public-repository"
source_url: "https://example.invalid/owned-project"
commit_sha: "replace-with-commit-sha"
method: "public git clone in isolated VM"
hash_sha256: "replace-with-hash"
confidence: "high"
pii_present: false
legal_basis: "authorized defensive review of owned repository"
notes: "No private access, no credential use, no code execution outside VM."
```

### 12.11.3 Template de achado de segredo

```yaml
finding_id: "FIND-2026-0301"
case_id: "CASE-2026-OSINT-030"
summary: "Possible API key marker in historical commit"
severity: "high"
confidence: "medium"
evidence:
  - "EV-2026-0301"
  - "EV-2026-0302"
value_handling: "redacted; not reproduced in report"
action_taken:
  - "owner notified"
  - "credential revoked by system owner"
  - "new credential issued through approved process"
status: "remediated"
```

### 12.11.4 Log de comandos

```bash
# Example: append command outputs to a case log with timestamps
LOG="/tmp/osint-lab/logs/collection.log"
{
  echo "===== $(date -Iseconds) gitleaks git ====="
  gitleaks git /tmp/osint-lab/owned-project --redact --report-format json \
    --report-path /tmp/osint-lab/reports/gitleaks-owned.json
  echo "===== $(date -Iseconds) cdxgen ====="
  cdxgen -o /tmp/osint-lab/reports/bom.json /tmp/osint-lab/owned-project
} >> "$LOG" 2>&1
```

---

## 12.12 Caso hipotetico autorizado

### 12.12.1 Cenario

Uma organizacao quer avaliar a exposicao tecnica de um repositorio publico proprio antes de um evento de contratacao. O pedido inclui verificar segredos no historico, inventariar dependencias e revisar licencas.

### 12.12.2 Declaracao

```yaml
case_id: "CASE-2026-OSINT-030"
objective: "Assess public code exposure and supply-chain hygiene of an owned repository"
authorized_by: "security ticket SEC-2026-301"
scope:
  - "one owned public repository"
  - "declared dependencies"
  - "public registry metadata"
out_of_scope:
  - "private repositories"
  - "exploitation or proof-of-concept execution"
  - "use of any discovered credential"
constraints:
  - "no credential use"
  - "no package installation from untrusted sources"
  - "redacted reports only"
```

### 12.12.3 PIRs

```text
PIR-1: Does the repository history contain secret markers?
PIR-2: Which dependencies are declared and what is the SBOM coverage?
PIR-3: Are any dependency licenses missing or conflicting?
PIR-4: Does public registry metadata match the official project source?
```

### 12.12.4 Execucao resumida

```bash
# Example: authorized local setup
mkdir -p /tmp/osint-lab/{logs,reports,evidence}

# Example: secret scan with redaction
gitleaks git /tmp/osint-lab/owned-project --redact \
  --report-format json --report-path /tmp/osint-lab/reports/gitleaks-owned.json

# Example: SBOM generation
cdxgen -o /tmp/osint-lab/reports/bom.json /tmp/osint-lab/owned-project
```

### 12.12.5 Achados hipoteticos

```yaml
- finding: "Historical commit contains a secret-shaped marker"
  confidence: "medium"
  impact: "Potential unauthorized access if value was valid."
  recommendation: "Confirm with owner; revoke and rotate through approved process."

- finding: "SBOM covers 146 of an estimated 150 components"
  confidence: "medium"
  impact: "Small visibility gap in transitive dependencies."
  recommendation: "Investigate generator coverage and add missing manifests."

- finding: "One dependency declares no license field"
  confidence: "high"
  impact: "Legal uncertainty for distribution."
  recommendation: "Escalate to compliance before release."

- finding: "Registry metadata points to the expected official repository"
  confidence: "high"
  impact: "Reduces concern about look-alike package in this check."
  recommendation: "Keep monitoring metadata changes."
```

### 12.12.6 Conclusao responsavel

```text
O repositorio apresentou um marcador de segredo no historico e uma lacuna pequena
na SBOM. Nenhum valor de segredo foi reproduzido ou testado. A acao recomendada
foi confirmar, revogar/rotacionar se valido, corrigir a SBOM e encaminhar a questao
de licenca ao time de compliance. O relatorio foi classificado como TLP:AMBER.
```

---

## 12.13 Checklists

### 12.13.1 Checklist de coleta de codigo

```text
[ ] Objetivo e autorizacao registrados
[ ] Fonte publica confirmada
[ ] Clone/consulta feito em VM isolada
[ ] Commit/tag exato registrado
[ ] Hash do artefato gerado
[ ] Nenhuma credencial utilizada
[ ] Nenhum codigo executado fora do laboratorio
[ ] Termos e limites de taxa respeitados
```

### 12.13.2 Checklist de segredos

```text
[ ] Scan de historico executado com redacao
[ ] Scan do diretorio de trabalho executado
[ ] Relatorio armazenado em local restrito
[ ] Falsos positivos justificados por evidencia
[ ] Valores nao reproduzidos no relatorio
[ ] Dono do sistema notificado
[ ] Credencial revogada/rotacionada se valida
[ ] Status de remediacao registrado
```

### 12.13.3 Checklist de SBOM e licencas

```text
[ ] SBOM gerada a partir de fonte autorizada
[ ] Formato e ferramenta registrados
[ ] Componentes e versoes revisados
[ ] Licencas ausentes listadas
[ ] Divergencias com lockfile investigadas
[ ] Hash da SBOM registrado
[ ] Limites de cobertura documentados
```

### 12.13.4 Checklist de cadeia de suprimentos

```text
[ ] Pacotes criticos identificados
[ ] Origem declarada conferida com docs oficiais
[ ] Pinning/lockfile revisado
[ ] Avisos publicos consultados sem exploit
[ ] Mudancas de mantenedor avaliadas
[ ] Forks desconhecidos evitados
[ ] Priorizacao baseada em exposicao real
```

### 12.13.5 Checklist etico final

```text
[ ] Nenhum segredo foi usado
[ ] Nenhum login foi testado
[ ] Nenhum sistema restrito foi acessado
[ ] Nenhum payload/exploit foi executado
[ ] Nenhuma acusacao publica sem evidencia
[ ] Dados pessoais foram minimizados
[ ] Divulgacao feita por canal oficial quando necessario
```

---

## 12.14 Erros comuns

| Erro | Correcao |
|---|---|
| "Vou testar a chave encontrada para ver se funciona" | Nunca usar; revogar e reportar |
| "gitleaks achou, logo e segredo valido" | Confirmar com o dono do sistema |
| "Marquei como falso positivo para limpar o relatorio" | Exigir evidencia da excecao |
| "Vou instalar o pacote suspeito para analisar" | Analise estatica em VM, sem execucao |
| "SBOM lista, logo esta completo" | Verificar cobertura e artefato real |
| "Licenca no manifesto basta" | Conferir LICENSE e NOTICE |
| "Fork com mesmo nome deve ser oficial" | Verificar repositorio declarado |
| "CVE critico sempre e emergencia" | Considerar exposicao e uso real |
| "Codigo publico pode ser copiado livremente" | Respeitar licenca e direitos autorais |

---

## Exercicios

1. Crie um repositorio local de teste com um placeholder de segredo ficticio e execute um scan com redacao.
2. Compare `git log -S` com `git grep` para o mesmo marcador e explique a diferenca.
3. Classifique cinco findings de um relatorio de segredos como reais, falsos positivos ou inconclusivos.
4. Escreva o passo a passo de resposta para uma chave de API exposta, sem usar a chave.
5. Consulto metadados publicos de um pacote de documentoacao e liste tres campos uteis.
6. Gere uma SBOM de um projeto de teste e conte os componentes com jq.
7. Explique tres limitacoes de SBOM com exemplos hipoteticos.
8. Compare duas licencas declaradas em projetos diferentes e descreva o cuidado de compliance.
9. Monte uma tabela com tres sinais de risco em forks e a verificacao correspondente.
10. Reformule "vou rodar o exploit para confirmar" em uma acao defensiva equivalente.

### Criterios de avaliacao dos exercicios

- A analise usa apenas fontes publicas e autorizadas?
- Nenhum segredo foi usado, validado ou divulgado?
- Comandos de scan foram executados com redacao?
- Cada achado tem evidencia, confianca e acao recomendada?
- SBOM e licencas foram tratadas como evidencia rastreavel?
- A resposta prioriza revogar, rotacionar e reportar?

---

## Referencias

- Gitleaks documentation, scanning commands and redaction options.
- CycloneDX documentation and cdxgen CLI guide for SBOM generation.
- SPDX specification and license identifier list.
- OSV.dev and OSV-Scanner documentation for public advisory queries.
- SLSA framework guidance on provenance and supply-chain integrity.
- NIST SP 800-161, supply chain risk management considerations.
- OWASP guidance on secrets management and dependency hygiene.
- FIRST, Traffic Light Protocol (TLP).
- LGPD — Lei 13.709/2018 and GDPR — Regulation (EU) 2016/679 when personal data appears in code or issues.

As referencias completas e atualizadas por tema aparecem nos capitulos correspondentes.
