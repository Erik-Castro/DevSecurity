---
layout: default
title: "13-fontes-profundas-dark-web"
---

# Capitulo 13 — Fontes Profundas e Dark Web

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Diferenciar surface web, deep web e dark web com precisao tecnica.
- Identificar riscos legais, operacionais e de seguranca ao lidar com fontes profundas.
- Definir quando o monitoramento defensivo e legitimo e quando ele cruza limites.
- Planejar coleta autorizada usando provedores licenciados e canais formais.
- Registrar evidencias de mencoes a marca, credenciais expostas e artefatos suspeitos.
- Avaliar credibilidade de fontes e separar alerta de prova.
- Construir um fluxo de triagem, escalonamento e denuncia com rastreabilidade.
- Proteger o analista e a organizacao contra contaminacao, malware e exposicao desnecessaria.
- Produzir relatorios defensivos sem ampliar danos ou divulgar dados sensiveis.
- Aplicar criterios de minimizacao, proporcionalidade e base legal em contextos de ameaca.

---

## 13.1 O que e deep web e o que e dark web

O termo "deep web" e frequentemente usado de forma errada. Em investigacao responsavel, a primeira tarefa e usar definicoes claras, porque confusao de vocabulario gera decisao ruim.

### 13.1.1 Camadas praticas da web

| Camada | Definicao pratica | Exemplos | Acesso tipico | Risco comum |
|---|---|---|---|---|
| Surface web | Conteudo publicamente indexavel e acessivel | Sites, blogs, docs publicos | Browser comum | Exposicao publica |
| Deep web | Conteudo nao indexado ou atras de autenticacao | Email, paineis internos, bases academicas, tickets | Credencial legitima | Excesso de acesso |
| Dark web | Redes ou servicos que exigem software/rede especifica e nao sao web comum | Servicos ocultos em redes anonimas | Cliente/rede especifica | Conteudo ilicito, malware, risco legal |
| Dados vazados/licenciados | Conjuntos obtidos por terceiros, as vezes fora de canais publicos | Feeds de breach licenciados, alertas de fraude | Contrato/API/licenca | Procedencia duvidosa, dados pessoais |

### 13.1.2 Distincao essencial

Deep web nao e sinonimo de crime. A maior parte da deep web e banal e legitima: caixa de email, sistemas internos, area do aluno, prontuario, ambiente de suporte, storage privado.

Dark web nao e sinonimo automatico de "fonte OSINT utilizavel". Ela contem conteudo ilicito, mercados criminosos, material abusivo e riscos severos. O simples fato de um dado existir la nao torna sua coleta, compra ou download legitimos.

### 13.1.3 Mapa mental

```text
                        FONTES DIGITAIS
                              |
      +-----------------------+-----------------------+
      |                       |                       |
 Surface web               Deep web                Dark web
 (publica)            (nao indexada)          (rede/servicos especificos)
      |                       |                       |
  indexavel              login/portal            acesso especial
  baixo atrito           legitima na maioria     alto risco
      |                       |                       |
      +-----------+-----------+-----------+-----------+
                  |                       |
         Monitoramento defensivo   Canais licenciados/autoridades
         autorizado e proporcional  quando houver base legal
```

### 13.1.4 Erros de definicao que causam incidente

```text
Erro 1: "Esta na deep web, entao e crime."
Correcao: deep web inclui sistemas normais com autenticacao.

Erro 2: "Esta na dark web, entao precisamos acessar para investigar."
Correcao: acesso direto pode ser ilegal, inseguro e desnecessario; prefira fontes licenciadas.

Erro 3: "Se vazou, podemos baixar e compartilhar."
Correcao: dado vazado pode conter dados pessoais, segredos e conteudo ilicito.

Erro 4: "Threat intelligence justifica qualquer coleta."
Correcao: finalidade defensiva nao elimina necessidade de base legal e autorizacao.
```

### 13.1.5 O que este capitulo considera "fonte profunda"

Neste manual, "fonte profunda" significa qualquer fonte relevante para OSINT defensivo que nao esteja simplesmente indexada na surface web e que exija cuidado adicional de acesso, procedencia ou legalidade. Isso inclui:

- bases autenticadas da propria organizacao;
- repositorios de parceiros sob contrato;
- feeds comerciais de exposicao e credenciais;
- alertas recebidos por CERT, ISAC, fornecedor ou autoridade;
- amostras submetidas legalmente para analise;
- referencias indiretas a conteudo em redes anonimas, sem acesso direto a mercados ilicitos.

O foco e defensivo: proteger marca, pessoas e infraestrutura.

---

## 13.2 Limites legais e eticos

Antes de qualquer monitoramento, o analista precisa de um limite claro. Em fontes profundas, a fronteira entre observacao legitima e conduta abusiva pode ser cruzada com um clique.

### 13.2.1 Principios aplicados

| Principio | Aplicacao em deep/dark web | Pergunta de controle |
|---|---|---|
| Legalidade | Verificar lei local, contrato e politica interna | Existe base legal para obter este dado? |
| Finalidade | Defender ativo, pessoa ou marca autorizada | Qual decisao este dado vai apoiar? |
| Proporcionalidade | Coletar o minimo necessario | Preciso do dado inteiro ou apenas do indicador? |
| Minimizacao | Nao armazenar dados pessoais excessivos | Posso mascarar ou registrar apenas hash/metadado? |
| Nao maleficencia | Nao financiar crime nem expor vitimas | Minha acao incentiva mercado ilicito? |
| Rastreabilidade | Registrar origem, hora, analista e autorizacao | Consigo explicar a procedencia em auditoria? |

### 13.2.2 Acoes explicitamente fora do escopo

Este manual nao ensina e nao recomenda:

- acessar mercados ilicitos;
- comprar dados roubados, credenciais ou acessos;
- interagir com criminosos para obter amostras;
- burlar paywalls, autenticacao ou controles tecnicos;
- participar de foruns fechados sem autorizacao legitima;
- baixar dumps para "verificar" sem base legal;
- orientar evasao de investigacao ou atribuicao para fins ilicitos.

Se um fornecedor ou terceiro propoe "acesso exclusivo" sem contrato, procedencia e controle legal, trate como risco, nao como oportunidade.

### 13.2.3 Base legal e autorizacao

```yaml
case_id: "OSINT-2026-013"
requester: "security-team"
authorized_assets:
  - "brand.example"
  - "executive names approved by legal"
  - "corporate domains"
purpose: "defensive monitoring of brand abuse and exposed credentials"
legal_basis: "legitimate interest documented by legal"
prohibited_actions:
  - "purchase of stolen data"
  - "direct interaction with illicit sellers"
  - "unauthorized access to private systems"
retention_days: 90
approvals:
  legal: "approved"
  security_manager: "approved"
```

O exemplo acima e ficticio. O ponto e o processo: sem finalidade, ativo autorizado e aprovacao, nao ha coleta.

### 13.2.4 Perguntas de parada

Interrompa a coleta e escale quando:

```text
- a fonte exige pagamento a ator desconhecido ou mercado ilicito;
- o material parece conter dados pessoais sensiveis fora do escopo;
- ha indicio de material ilegal grave;
- a coleta exige criar conta enganosa ou assumir identidade falsa;
- o analista nao consegue explicar a procedencia do dado;
- a acao pode alertar criminosos ou comprometer investigacao oficial.
```

### 13.2.5 Jurisdicao e efeito colateral

Mesmo quando a observacao parece passiva, podem existir riscos:

- leis locais sobre acesso a sistemas e dados;
- regras de protecao de dados pessoais;
- termos contratuais de provedores;
- obrigacoes de notificacao;
- contaminacao de evidencias em caso judicial;
- exposicao a conteudo traumatico ou ilegal.

Em caso de duvida, o caminho seguro e consultar juridico/compliance e usar canais formais.

---

## 13.3 Riscos operacionais e de seguranca

Fontes profundas e mencoes associadas a dark web tem risco elevado. O investigador pode se contaminar tecnicamente, expor a organizacao ou sofrer dano pessoal.

### 13.3.1 Matriz de riscos

| Risco | Como acontece | Impacto | Controle |
|---|---|---|---|
| Malware | Download de arquivo "amostra" | Comprometimento do ambiente | Ambiente isolado, sem executar arquivos |
| Contaminacao de caso | Misturar dados pessoais com corporativos | Violacao de privacidade | Minimizacao e segregacao |
| Atribuicao | Uso de conta pessoal/rede exposta | Exposicao do analista | OPSEC, contas de servico, processo |
| Fraude de fonte | Ator vende dado falso | Decisao errada | Corroboracao e procedencia |
| Risco legal | Coleta sem base legal | Processo/sancao | Aprovacao e trilha de auditoria |
| Dano psicologico | Exposicao a conteudo extremo | Saude do analista | Rotacao, suporte, limites |
| Vazamento | Compartilhar print bruto | Amplificacao de dano | Redacao, mascaramento, need-to-know |

### 13.3.2 Riscos tecnicos comuns

```text
- Arquivos compactados com payload malicioso.
- Links que exploram navegador ou capturam fingerprint.
- Documentos com macros ou scripts.
- Iscas para identificar investigadores.
- "Amostras" com trackers unicos.
- Extensoes e plugins que vazam contexto.
```

### 13.3.3 Riscos humanos

O analista pode sofrer pressao por urgencia:

```text
"Achamos credenciais da empresa num forum, precisamos entrar agora e confirmar."
```

Resposta madura:

```text
1. Nao entrar em fonte ilicita.
2. Registrar o alerta recebido e sua procedencia.
3. Acionar provedor licenciado ou canal interno autorizado.
4. Validar impacto por sinais internos: tentativas de login, resets, MFA.
5. Proteger contas potencialmente afetadas.
```

### 13.3.4 Higiene operacional

Checklist minimo antes de processar qualquer artefato:

- caso aberto com ID e autorizacao;
- ambiente de analise isolado e atualizado;
- conta e dispositivo dedicados;
- captura de metadados sem abrir arquivo suspeito no host principal;
- hash calculado antes de qualquer manipulacao;
- armazenamento com controle de acesso;
- politica de retencao definida.

### 13.3.5 O que nao registrar

Nao registre no relatorio operacional:

- dados pessoais desnecessarios de terceiros;
- conteudo ilegal sensivel;
- links para mercados ou servicos ilicitos;
- instrucoes que facilitem acesso criminoso;
- credenciais completas em texto claro.

Quando precisar provar existencia, prefira:

- hash do artefato;
- timestamp;
- descricao tecnica;
- identificador interno;
- captura redigida;
- referencia ao ticket do fornecedor/licenca.

---

## 13.4 Casos de uso defensivos e autorizados

Monitoramento de fontes profundas so faz sentido quando apoia uma decisao defensiva. Abaixo estao casos comuns e seguros.

### 13.4.1 Casos legitimos

| Caso | Objetivo | Fonte segura | Saida esperada |
|---|---|---|---|
| Brand protection | Detectar uso indevido de marca | Alertas licenciados, DNS, certificados, takedown | Lista de dominios/contas para acao |
| Credential exposure | Saber se emails corporativos aparecem em exposicoes | Provedor licenciado, logs internos | Reset/MFA/revogacao |
| Executive protection | Reduzir exposicao publica | Fontes publicas e avaliacao autorizada | Hardening de perfis |
| Fraud response | Confirmar campanha contra clientes | Tickets, phishing inbox, parceiro | Bloqueio e comunicacao |
| Supply chain | Monitorar menção a fornecedor critico | Threat intel contratada | Avaliacao de risco |
| Incident response | Correlacionar indicador com incidente | Telemetria interna + feed autorizado | Contencao e IOC |

### 13.4.2 Caso hipotetico autorizado: mencao a marca

```text
Cenario: a equipe de seguranca recebe alerta de um provedor licenciado informando que
o dominio "brand-example-login.com" foi mencionado em canal associado a fraude.

Autorizacao: time de seguranca da marca, com contrato ativo com o provedor.
Objetivo: proteger clientes e derrubar infraestrutura de phishing.
```

Fluxo defensivo:

1. Receber alerta com metadados minimos.
2. Validar dominio por DNS, WHOIS/RDAP e certificado.
3. Verificar se a marca possui ativo legitimo semelhante.
4. Coletar evidencia da pagina publica de phishing, se existir.
5. Abrir ticket de takedown e bloqueio interno.
6. Registrar indicadores sem copiar dados de terceiros.

### 13.4.3 Caso hipotetico autorizado: credencial exposta

```text
Cenario: provedor licenciado informa que houve exposicao associada ao dominio
corporativo example.com. O provedor nao entrega senha em claro; entrega apenas
contagem, data e tipo de artefato.
```

Tratamento correto:

- confirmar escopo do dominio;
- acionar IAM para reset preventivo;
- revisar MFA e sessoes;
- buscar tentativas de credential stuffing;
- comunicar usuarios com orientacao clara;
- nao tentar "testar" credenciais em servicos.

Tratamento incorreto:

- pedir a senha vazada;
- comprar o dump;
- acessar contas para confirmar;
- encaminhar lista completa por chat aberto.

### 13.4.4 Caso hipotetico autorizado: executivo citado

```text
Cenario: analista recebe alerta de que nome de executivo aprovado consta em lista
circulante associada a fraude. Nao ha prova de dano imediato.
```

Acoes proporcionais:

- confirmar que o executivo esta no escopo autorizado;
- validar se o dado e publico, inferido ou sensivel;
- envolver seguranca fisica/juridico conforme politica;
- reduzir exposicao publica desnecessaria;
- evitar busca invasiva por familiares e terceiros.

### 13.4.5 Criterio de proporcionalidade

```text
Pergunta: preciso do dado bruto?
Se nao: use indicador derivado (hash, dominio, data, contagem).

Pergunta: preciso identificar uma pessoa?
Se nao: mantenha pseudonimo ou identificador interno.

Pergunta: preciso armazenar por 1 ano?
Se nao: reduza retencao ao minimo operacional/legal.
```

---

## 13.5 Fontes e modelos de acesso seguro

O ponto central deste capitulo e: para risco alto, prefira intermediacao confiavel. O analista nao precisa "entrar na dark web" para fazer bom trabalho defensivo.

### 13.5.1 Modelos de acesso

| Modelo | Descricao | Quando usar | Vantagem | Restricao |
|---|---|---|---|---|
| Feed licenciado | Provedor entrega alertas/indicadores | Monitoramento continuo | Contrato e trilha | Custo e dependencia |
| Parceria CERT/ISAC | Compartilhamento setorial | Incidentes e campanhas | Contexto confiavel | Escopo limitado |
| Canal interno | Logs, SOC, IAM, antifraude | Confirmar impacto | Dado confiavel | Nao ve fora |
| Autoridade/denuncia | Policia, canal oficial | Crime evidente | Acao legal | Tempo de resposta |
| Fonte publica relacionada | DNS, site, certificado, postagem publica | Corroborar alerta | Baixo risco | Pode ser incompleto |

### 13.5.2 O que pedir a um provedor licenciado

```yaml
provider_due_diligence:
  legal_review: true
  data_provenance_documented: true
  collection_method_documented: true
  no_purchase_of_illegal_access: true
  pii_minimization_controls: true
  retention_policy: "defined"
  takedown_support: true
  audit_logs: true
  api_access: true
  redaction_options: true
```

Se o provedor nao explica procedencia, nao contrate para uso sensivel.

### 13.5.3 Perguntas de due diligence

- Qual e a origem dos dados?
- O provedor compra acesso ou dados de atores criminosos?
- Como dados pessoais sao minimizados?
- O dado pode ser usado para defesa e notificacao?
- Existe log de consulta?
- E possivel receber apenas indicadores, sem conteúdo bruto?
- Como o provedor trata falsas associacoes?
- Existe suporte para preservacao de evidencia?

### 13.5.4 Fluxo de monitoramento defensivo

```text
[Ativos autorizados]
      |
      v
[Consulta/licenca/feed] ---> [Triagem automatica] ---> [Correlacao interna]
      |                              |                          |
      v                              v                          v
[Procedencia valida?]           [Falso positivo?]        [Impacto real?]
      |                              |                          |
   nao| sim                        sim| nao                  nao| sim
      v                              v                          v
 [Descartar/escala]             [Fechar com nota]        [Contencao/denuncia]
```

### 13.5.5 Coleta minima recomendada

Para um alerta de exposicao, normalmente basta:

- identificador do alerta;
- data/hora;
- ativo afetado (dominio, email mascarado, marca);
- tipo de exposicao;
- confianca da fonte;
- acao recomendada;
- referencia de caso interno.

Nao e necessario guardar o material bruto quando isso aumenta risco.

### 13.5.6 Exemplo de registro seguro

```json
{
  "case_id": "OSINT-2026-013",
  "source_type": "licensed_feed",
  "source_name": "provider-redacted",
  "alert_id": "ALRT-7781",
  "observed_at": "2026-12-10T13:22:00Z",
  "asset": "brand.example",
  "finding_type": "brand_mention",
  "confidence": "medium",
  "contains_pii": false,
  "raw_artifact_stored": false,
  "action": "validate_public_domain_and_open_takedown"
}
```

### 13.5.7 Exemplo de registro inseguro

```json
{
  "case_id": "OSINT-2026-013",
  "source_type": "unknown_forum",
  "source_name": "hidden-market",
  "raw_artifact_stored": true,
  "contains_pii": true,
  "notes": "downloaded full dump and shared in chat"
}
```

O segundo exemplo cria risco legal, de privacidade e de seguranca.

---

## 13.6 Evidencia, cadeia de custodia e preservacao

Quando um alerta pode virar incidente, acao juridica ou takedown, a evidencia precisa ser confiavel.

### 13.6.1 O que conta como evidencia

| Item | Valor | Como capturar com seguranca |
|---|---|---|
| Metadados do alerta | Medio | Exportar JSON do provedor |
| Dominio/URL publico | Alto | Registrar DNS, HTTP headers, screenshot redigido |
| Hash de artefato | Alto | Calcular SHA-256 em ambiente isolado |
| Log interno | Alto | Exportar do SIEM/IAM |
| Print sem contexto | Baixo | Evitar como unica prova |
| Rumor sem procedencia | Muito baixo | Nao usar como conclusao |

### 13.6.2 Cadeia de custodia minima

```text
1. Receber alerta.
2. Gerar ID de evidencia.
3. Registrar quem coletou, quando e por qual canal.
4. Calcular hash de arquivos relevantes.
5. Armazenar em local com controle de acesso.
6. Registrar toda transformacao (copia, redacao, exportacao).
7. Preservar trilha de aprovacao e compartilhamento.
```

### 13.6.3 Modelo de evidencia

```yaml
evidence_id: "EVD-2026-013-001"
case_id: "OSINT-2026-013"
collected_at: "2026-12-10T13:25:00Z"
collected_by: "analyst-a"
source:
  type: "licensed_feed"
  reference: "ALRT-7781"
description: "Alert metadata indicating brand mention associated with suspicious domain"
storage_path: "restricted://cases/OSINT-2026-013/evidence/"
sha256: "redacted-example-hash"
contains_pii: false
legal_hold: false
notes: "No raw illicit content stored; only metadata and public corroboration"
```

### 13.6.4 Hash e integridade

Calcular hash nao significa abrir ou executar o conteudo. E uma forma de identificar artefatos.

```bash
# Example: hash a file already stored in an authorized evidence location
sha256sum evidence/alert-metadata.json
```

```python
# Example: compute SHA-256 for an authorized local artifact
from pathlib import Path
import hashlib

def sha256_file(path: str) -> str:
    digest = hashlib.sha256()
    with Path(path).open("rb") as file_handle:
        for chunk in iter(lambda: file_handle.read(8192), b""):
            digest.update(chunk)
    return digest.hexdigest()

if __name__ == "__main__":
    print(sha256_file("evidence/alert-metadata.json"))
```

O codigo acima e seguro para metadados ou arquivos ja autorizados. Nao use para justificar coleta de material ilicito.

### 13.6.5 Redacao de evidencias

Antes de compartilhar:

- mascarar emails (`a***@example.com`);
- remover credenciais;
- remover documentos de terceiros;
- ocultar dados pessoais sem relevancia;
- remover links para locais ilicitos;
- manter apenas o necessario para a decisao.

### 13.6.6 Tabela de decisao de armazenamento

| Pergunta | Se sim | Se nao |
|---|---|---|
| O dado e necessario para a acao? | Armazenar minimo | Nao armazenar |
| Contem PII desnecessaria? | Redigir/mascarar | Pode manter controle |
| A procedencia e confiavel? | Registrar fonte | Marcar como nao verificado |
| Existe risco legal no bruto? | Guardar apenas metadado | Avaliar hash/redacao |
| Vai para denuncia? | Preservar cadeia de custodia | Seguir retencao padrao |

---

## 13.7 Triagem, correlacao e resposta

Um alerta de "dark web" pode ser falso, antigo, irrelevante ou critico. O valor esta na triagem.

### 13.7.1 Fluxo de triagem

```text
Alerta recebido
  -> validar procedencia
  -> identificar ativo afetado
  -> classificar tipo
  -> corroborar com fonte publica/interna
  -> estimar impacto
  -> definir acao
  -> documentar resultado
```

### 13.7.2 Perguntas de triagem

| Pergunta | Resposta esperada |
|---|---|
| O ativo e nosso? | Dominio, marca, email, app, pessoa autorizada |
| A fonte e confiavel? | Contrato, historico, rastreabilidade |
| O dado e atual? | Data observada e data do evento |
| Existe corroboracao? | DNS, login logs, phishing page, ticket |
| Ha risco imediato? | Conta ativa, fraude em curso, campanha ativa |
| Precisa denuncia? | Crime, ameaca, exposicao relevante |

### 13.7.3 Matriz de severidade

| Severidade | Exemplo | Acao inicial |
|---|---|---|
| Baixa | Menção antiga sem ativo valido | Registrar e monitorar |
| Media | Marca mencionada com dominio suspeito | Validar e preparar takedown |
| Alta | Credencial corporativa possivelmente exposta | Reset, MFA, busca interna |
| Critica | Fraude ativa contra clientes ou acesso confirmado | Incidente, bloqueio, juridico |

### 13.7.4 Correlacao segura

Correlacione com fontes que voce controla ou que sao publicas:

```text
- DNS e certificados do dominio suspeito.
- Pagina publica de login falso.
- Logs de autenticacao e tentativas falhas.
- Alertas de antifraude.
- Tickets de suporte de clientes.
- Repositorios publicos com segredos acidentalmente expostos.
```

Nao correlacione com:

- compra de amostras;
- testes de login com credenciais roubadas;
- contato com ator criminoso.

### 13.7.5 Playbook de credencial exposta

```yaml
playbook: exposed_credential_alert
trigger: "licensed provider alert"
steps:
  - id: 1
    action: "validate alert metadata and scope"
    owner: "osint-analyst"
  - id: 2
    action: "check if account exists in IAM"
    owner: "iam"
  - id: 3
    action: "force password reset and revoke sessions"
    owner: "iam"
  - id: 4
    action: "review auth logs for suspicious access"
    owner: "soc"
  - id: 5
    action: "notify affected user through official channel"
    owner: "support"
  - id: 6
    action: "record evidence and close with lessons learned"
    owner: "osint-analyst"
```

### 13.7.6 Playbook de marca mencionada

```yaml
playbook: brand_mention_alert
trigger: "provider alert or public report"
steps:
  - id: 1
    action: "confirm brand asset and scope"
  - id: 2
    action: "collect public indicators only"
  - id: 3
    action: "correlate with domain, certificate, hosting"
  - id: 4
    action: "classify as impersonation, typo, or unrelated"
  - id: 5
    action: "submit takedown/abuse request"
  - id: 6
    action: "monitor for recurrence"
```

### 13.7.7 Indicadores uteis

| Tipo | Exemplo | Uso defensivo |
|---|---|---|
| Dominio | `brand-example-login.com` | Bloqueio/takedown |
| Hash | SHA-256 de artefato autorizado | Identificacao |
| Email mascarado | `a***@example.com` | Reset direcionado |
| Timestamp | `2026-12-10T13:22:00Z` | Timeline |
| ASN/IP publico | IP de pagina de phishing | Infra mapping |
| Marca/keyword | nome da marca | Deteccao |

Evite usar dados pessoais de terceiros como indicador principal quando um identificador tecnico resolve.

---

## 13.8 Denuncia, escalonamento e comunicacao

Nem todo alerta vira denuncia formal, mas todo alerta critico precisa de caminho de escalonamento.

### 13.8.1 Quando escalar internamente

- exposicao de credencial corporativa;
- campanha de phishing ativa;
- uso de marca em fraude;
- risco a executivo ou funcionario em escopo;
- indicio de vazamento de dados de clientes;
- ameaca credível que exija seguranca fisica.

### 13.8.2 Quando envolver autoridade

Envolva canal juridico/autoridade quando houver:

- crime evidente;
- extorsao;
- fraude em andamento;
- exposicao de dados protegidos;
- ameaca a integridade fisica;
- ordem legal ou obrigacao de notificacao.

O analista OSINT nao deve conduzir "negociacao" com criminosos. O papel e preservar evidencias e informar os responsaveis.

### 13.8.3 Modelo de denuncia interna

```markdown
# Internal Escalation Report

- Case ID: OSINT-2026-013
- Date: 2026-12-10
- Analyst: analyst-a
- Authorized scope: brand.example
- Summary: Licensed provider alert indicated possible brand impersonation domain.
- Public corroboration: DNS resolves; landing page imitates login.
- PII stored: no
- Raw illicit content stored: no
- Risk: high
- Recommended action: takedown, block domain, warn support team
- Legal/compliance notified: yes
```

### 13.8.4 Comunicacao com areas parceiras

| Area | O que precisa saber | O que nao precisa receber |
|---|---|---|
| SOC | indicadores tecnicos e urgencia | narrativa especulativa |
| IAM | contas/dominios afetados | dump bruto |
| Juridico | base legal, risco, evidencias preservadas | dados excessivos |
| Atendimento | mensagem segura ao cliente | detalhes internos sensiveis |
| Executivos | impacto e decisao | links para conteudo ilicito |

### 13.8.5 Linguagem segura

Use linguagem baseada em evidencia:

```text
Inseguro: "A empresa foi hackeada e os dados estao na dark web."
Seguro: "Recebemos alerta de provedor licenciado sobre possivel exposicao associada ao dominio.
      A corroboracao interna ainda esta em andamento; nao ha confirmacao de acesso indevido."
```

### 13.8.6 Erros de comunicacao

- tratar alerta como confirmação;
- encaminhar rumor para canais amplos;
- expor nomes de vitimas sem necessidade;
- compartilhar capturas com dados pessoais;
- usar termos sensacionalistas.

---

## 13.9 Falsos positivos, golpes e limites de atribuicao

O ecossistema de vazamentos e fraude tem incentivo para mentira. Existem vendedores, golpistas e atores que fabricam "dados vazados" para ganhar reputacao ou dinheiro.

### 13.9.1 Sinais de alerta de procedencia

| Sinal | Por que preocupa | Acao |
|---|---|---|
| Fonte anonima sem historico | Pode fabricar dado | Exigir corroboracao |
| Amostra grande demais | Pode conter dados de terceiros | Nao receber bruto |
| Pedido de pagamento | Incentivo criminoso | Recusar e escalar |
| Pressao por urgencia | Tatica de manipulacao | Seguir playbook |
| Dados genericos | Facil de montar com OSINT | Marcar baixa confianca |
| Inconsistencia temporal | Reaproveitamento de vazamento antigo | Verificar datas |

### 13.9.2 Tipos de falso positivo

```text
- Nome de marca parecido, mas empresa diferente.
- Dominio antigo sem relacao com campanha atual.
- "Vazamento" composto por dados publicos.
- Email corporativo citado sem credencial real.
- Captura adulterada.
- Reuso de incidente antigo como se fosse novo.
```

### 13.9.3 Checklist de verificacao

- A fonte tem contrato ou trilha de confianca?
- O ativo citado pertence ao escopo?
- O timestamp faz sentido?
- Existe corroboracao independente?
- O dado pode ter sido montado com informacoes publicas?
- O impacto foi observado internamente?
- A conclusao esta maior do que a evidencia?

### 13.9.4 Confidence scoring simples

| Nivel | Criterio | Exemplo |
|---|---|---|
| Alta | Fonte confiavel + corroboracao interna/publica + ativo confirmado | dominio de phishing ativo e registrado |
| Media | Fonte confiavel, sem corroboracao completa | alerta licenciado sem impacto interno |
| Baixa | Fonte fraca ou dado ambiguo | menção sem ativo verificavel |
| Muito baixa | rumor anonimo, sem evidencias | postagem sem procedencia |

### 13.9.5 Regra de ouro

```text
Nao confunda "mencionado" com "comprometido".
Nao confunda "exposto" com "explorado".
Nao confunda "vazado" com "verificado".
```

---

## 13.10 Caso pratico hipotetico: alerta de mencao e dominio suspeito

Este caso e ficticio e autorizado. O objetivo e mostrar como trabalhar sem acessar mercados ilicitos.

### 13.10.1 Cenario

Uma empresa ficticia, Acme Payments, contrata monitoramento de marca. O provedor envia alerta:

```json
{
  "alert_id": "ALRT-9001",
  "asset": "acme-payments.example",
  "category": "brand_mention",
  "confidence": "medium",
  "observed_at": "2026-12-11T09:30:00Z",
  "summary": "Brand name mentioned in a fraud-related source; suspicious domain observed",
  "indicator": "acme-payments-support.example"
}
```

O provedor nao envia conteudo bruto. Apenas metadados.

### 13.10.2 Objetivo do analista

- validar se o dominio e realmente suspeito;
- verificar risco para clientes;
- abrir acao de bloqueio/takedown;
- registrar evidencias defensivas.

### 13.10.3 Passos executados

1. Confirmar que `acme-payments.example` esta no escopo.
2. Consultar DNS do indicador.
3. Consultar certificado TLS.
4. Acessar apenas a pagina publica, se existir, com ambiente seguro.
5. Capturar evidencias redigidas.
6. Correlacionar com tickets de suporte.
7. Escalar para SOC e juridico.

### 13.10.4 Evidencia publica corroborativa

```text
- DNS: acme-payments-support.example resolves to public hosting IP.
- TLS: certificate issued recently for look-alike domain.
- Public page: login form imitating Acme branding.
- Internal: support received 2 customer complaints in same hour.
```

### 13.10.5 Decisao

```text
Classificacao: phishing/brand impersonation.
Confianca: alta.
Acao: bloquear dominio, solicitar takedown, publicar alerta interno.
Nao fazer: buscar "kit completo" em fonte ilicita.
```

### 13.10.6 Relatorio final

```markdown
## Finding

Suspicious public domain impersonating Acme Payments brand.

## Evidence

- Licensed alert metadata (ALRT-9001)
- DNS/TLS records
- Redacted screenshot of public phishing page
- Support tickets

## Impact

Potential credential theft from customers.

## Recommended actions

- Submit abuse/takedown request
- Block domain in corporate security controls
- Notify fraud response team
- Monitor for similar domains
```

### 13.10.7 O que este caso ensina

- O alerta inicial foi apenas um gatilho.
- A confirmacao veio de fontes publicas e internas.
- Nenhum mercado ilicito foi acessado.
- Nenhum dado bruto desnecessario foi armazenado.
- A acao foi defensiva e proporcional.

---

## 13.11 Checklist de seguranca e conformidade

### 13.11.1 Antes da coleta

```text
[ ] Existe caso autorizado e ID registrado?
[ ] O ativo esta no escopo?
[ ] A base legal foi validada?
[ ] O objetivo e defensivo e claro?
[ ] A fonte tem procedencia confiavel?
[ ] O plano de minimizacao esta definido?
[ ] O ambiente de analise esta isolado?
[ ] O prazo de retencao esta definido?
```

### 13.11.2 Durante a triagem

```text
[ ] Estou coletando apenas o minimo necessario?
[ ] Estou evitando baixar conteudo bruto?
[ ] Estou registrando data, fonte e analista?
[ ] Estou separando fato de hipotese?
[ ] Existe risco de PII desnecessaria?
[ ] Preciso escalar para juridico/compliance?
```

### 13.11.3 Antes de compartilhar

```text
[ ] O relatorio contem apenas evidencias necessarias?
[ ] Dados pessoais foram mascarados?
[ ] Links/nomes de mercados ilicitos foram removidos?
[ ] A linguagem evita acusacao sem prova?
[ ] O destinatario tem necessidade de saber?
[ ] A recomendacao e defensiva e acionavel?
```

### 13.11.4 Gatilhos de escalonamento

| Gatilho | Escalar para | Tempo |
|---|---|---|
| Phishing ativo | SOC, fraude, juridico | Imediato |
| Credencial corporativa exposta | IAM, SOC | Imediato |
| Dados de cliente expostos | Juridico, privacidade, IR | Imediato |
| Ameaça a pessoa | Seguranca fisica, juridico | Imediato |
| Menção sem corroboracao | Analista senior | Proximo ciclo |

---

## 13.12 Exercicios praticos

### Exercicio 1 — Classificacao de fontes

Classifique os itens abaixo como surface, deep, dark ou feed licenciado:

1. pagina publica de login;
2. portal interno de RH com senha;
3. alerta de provedor sobre exposicao de email;
4. servico oculto acessado por rede especifica;
5. repositorio publico no GitHub.

### Exercicio 2 — Decisao de proporcionalidade

Voce recebe um alerta de possivel exposicao de 500 emails corporativos. Marque a melhor acao:

- A) pedir o dump completo para conferir manualmente;
- B) validar metadados, acionar IAM e SOC, e solicitar apenas indicadores necessarios;
- C) testar as credenciais em sistemas internos;
- D) publicar alerta publico com todos os emails.

Justifique sua resposta.

### Exercicio 3 — Redacao segura

Reescreva a frase abaixo em linguagem segura:

```text
"Confirmamos que hackers venderam todas as senhas da empresa na dark web."
```

### Exercicio 4 — Plano de caso

Monte um plano de 10 linhas para o caso ficticio:

```text
Marca: exemplo-bank.example
Alerta: dominio semelhante usado em possivel phishing
Fonte: provedor licenciado
Restricao: nao acessar mercados ilicitos, nao coletar PII desnecessaria
```

### Exercicio 5 — Triagem de falso positivo

Um alerta cita `example-bank.support`. A empresa real e `example-bank.example`. Liste 5 verificacoes antes de concluir impersonacao.

### Exercicio 6 — Registro de evidencia

Crie um JSON de evidencia com os campos:

- case_id
- evidence_id
- source_type
- observed_at
- asset
- contains_pii
- raw_artifact_stored
- action

Use valores ficticios.

---

## 13.13 Resumo do capitulo

- Deep web e dark web nao sao a mesma coisa.
- Nem toda fonte profunda e criminosa; nem toda fonte "util" e aceitavel.
- Em monitoramento defensivo, prefira provedores licenciados, dados internos e corroboracao publica.
- Nunca compre dados roubados, nunca acesse mercados ilicitos e nunca trate alerta como prova.
- Minimizacao e redacao protegem vitimas e reduzem risco legal.
- Evidencia boa e rastreavel, proporcional e verificavel.
- O objetivo de OSINT defensivo e reduzir dano, nao ampliar exposicao.

---

## 13.14 Referencias e leituras recomendadas

- NIST, *Computer Security Incident Handling Guide* (SP 800-61).
- NIST, *Guide to Cyber Threat Information Sharing* (SP 800-150).
- FIRST, *Common Vulnerability Scoring System* e materiais de resposta a incidentes.
- ENISA, materiais sobre threat intelligence e information sharing.
- CISA, orientacoes sobre phishing, takedown e protecao de credenciais.
- OWASP, *Threat Intelligence* e guias de resposta para exposicao de credenciais.
- Documentacao do seu provedor licenciado de threat intelligence (compliance e procedencia).

Leituras institucionais devem ser priorizadas sobre blogs anonimos. Em temas de risco legal, consulte tambem a politica interna e o juridico da organizacao.

---

## 13.15 Glossario rapido

| Termo | Definicao |
|---|---|
| Deep web | Conteudo nao indexado ou autenticado, geralmente legitimo |
| Dark web | Servicos/redes que exigem acesso especifico, com risco elevado |
| Feed licenciado | Fonte contratada que fornece alertas/indicadores com termos definidos |
| Procedencia | Origem rastreavel de um dado |
| Minimizacao | Coletar apenas o necessario |
| Redacao | Remover dados sensiveis antes de compartilhar |
| Takedown | Processo de solicitar remocao de conteudo/dominio abusivo |
| Indicador | Dado tecnico usado para deteccao ou correlacao |
| Falso positivo | Alerta que parece relevante, mas nao e |
| Corroboracao | Confirmacao por fonte independente |
