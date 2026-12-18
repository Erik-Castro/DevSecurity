---
layout: default
title: "03-opsec-investigador"
---

# Capitulo 3 — OPSEC do Investigador

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Explicar por que OPSEC do investigador e parte da etica OSINT.
- Construir um threat model pessoal para investigacoes autorizadas.
- Separar identidades, dispositivos e ambientes de coleta.
- Reduzir vazamento de informacao por navegador, rede e metadados.
- Avaliar riscos de VPN, Tor, contas descartaveis e servicos de terceiros.
- Evitar contaminacao entre caso pessoal, corporativo e laboratorio.
- Criar uma rotina de higiene operacional antes, durante e depois da coleta.
- Registrar decisoes OPSEC sem expor metodos sensiveis no relatorio final.
- Reconhecer sinais de que uma atividade de coleta esta sendo atribuida ao analista.
- Aplicar OPSEC proporcional ao risco do caso.

---

## 3.1 OPSEC nao e sinonimo de anonimato absoluto

OPSEC (Operational Security) e o processo de proteger informacoes e atividades que podem revelar intencoes, metodos, fontes ou identidade do investigador. Em OSINT, OPSEC existe para proteger tres coisas:

1. **O caso**: evitar que o alvo descubra a investigacao e destrua evidencias.
2. **O analista**: reduzir risco de retaliacao, assedio ou atribuicao indevida.
3. **A organizacao**: evitar vazamento de escopo, fontes e relatorios.

Anonimato absoluto nao existe. O objetivo e reduzir risco de forma proporcional, documentada e legal.

### 3.1.1 O que OPSEC nao deve ser

Nao use OPSEC para:

- burlar leis ou termos de servico de forma abusiva;
- esconder atividade ilegal;
- assediar ou vigiar pessoas;
- evadir responsabilidade por erro operacional;
- justificar coleta excessiva.

OPSEC etico protege uma atividade legitima. Nao transforma atividade abusiva em aceitavel.

### 3.1.2 Exemplo de necessidade proporcional

```text
Caso A: levantamento passivo de subdominios da propria empresa.
OPSEC necessaria: ambiente separado, logs, sem contas pessoais, baixo risco.

Caso B: verificacao de campanha de fraude que ja mirava o analista。
OPSEC necessaria: revisao de ameaca, isolamento forte, menos interacao direta, escalonamento.
```

---

## 3.2 Threat model do investigador

Antes de escolher ferramentas, entenda contra quem voce esta protegendo.

### 3.2.1 Modelo simples

Responda:

1. Quem pode se interes sar em saber que estou investigando?
2. O que ele pode observar?
3. Quais dados pessoais ou corporativos podem ser expostos?
4. Qual e o impacto se eu for identificado?
5. Qual e o impacto se fontes forem descobertas?
6. Que nivel de protecao e proporcional?

### 3.2.2 Atores comuns

| Ator | Capacidade | Risco |
|---|---|---|
| Alvo innocente | Pode perceber visits e reclamar | Mal-entendido/ToS |
| Alvo malicioso | Pode monitorar logs e retaliar | Ameaca/doxxing |
| Plataforma | Vê IP, conta, padrao de uso | Bloqueio/retencao de conta |
| Terceiro observador | Correlaciona atividade publica | Vazamento de escopo |
| Insider | Acessa relatorio interno | Vazamento de fontes |
| Atacante de supply chain | Compromete ferramenta | Roubo de dados do caso |

### 3.2.3 Matriz de risco

| Impacto \ Probabilidade | Baixa | Media | Alta |
|---|---|---|---|
| Alto | Medio | Alto | Critico |
| Medio | Baixo | Medio | Alto |
| Baixo | Baixo | Baixo | Medio |

### 3.2.4 Exemplo preenchido

```yaml
case: "brand impersonation"
actors:
  - "fraudster monitoring public mentions"
observable:
  - "IP address"
  - "browser fingerprint"
  - "account handles"
impact: "medium"
likelihood: "medium"
risk: "medium"
controls:
  - "dedicated browser profile"
  - "no direct interaction"
  - "corporate VPN"
  - "minimal data collection"
```

---

## 3.3 Separacao de ambientes

A regra mais util em OPSEC OSINT e separar contexto.

### 3.3.1 Camadas recomendadas

```text
Host pessoal
  -> VM corporativa/autorizada
     -> perfil de navegador por caso
        -> contas dedicadas quando necessario
           -> ferramentas de coleta
```

### 3.3.2 O que separar

- navegador pessoal vs laboratorio;
- conta pessoal vs conta de investigacao;
- email corporativo vs email de servico;
- disco de caso vs download pessoal;
- seletores/cookies de redes sociais;
- chaves API de producao vs de teste;
- repositorios de script vs dados de evidencia.

### 3.3.3 Regra de contaminacao

Se um artefato foi usado em contexto pessoal, nao reutilize no caso.

Exemplos:

```text
Ruim: baixar PDF suspeito na maquina pessoal e depois copiar para o caso.
Bom: baixar diretamente na VM de laboratorio e gerar hash la.
```

### 3.3.4 Perfis de navegador

Use perfis distintos para:

- coleta geral;
- redes sociais publicas;
- fontes comerciais;
- alvos sensiveis.

Cada perfil deve ter:

- sem login pessoal;
- historico separado;
- extensoes minimas;
- configuracao documentada;
- politica de limpeza.

---

## 3.4 Rede e atribuicao

IP, DNS, horario e padrao de requisicoes podem revelar atividade.

### 3.4.1 O que a plataforma pode ver

- IP de origem;
- User-Agent;
- idioma e timezone;
- resolucao de tela;
- fontes instaladas;
- WebGL/canvas fingerprint;
- cookies e login;
- horario e frequencia de acessos.

### 3.4.2 VPN

VPN muda o ponto de saida da conexao, mas nao resolve tudo.

Vantagens:

- reduz exposicao de IP residencial;
- ajuda a separar redes;
- facilita politica corporativa.

Limitacoes:

- provedor pode registrar logs;
- DNS/WebRTC pode vazar se mal configurado;
- login revela identidade;
- padrao comportamental permanece.

Checklist:

```text
[ ] Uso VPN aprovada pela organizacao?
[ ] DNS vai pelo tunel?
[ ] WebRTC testado?
[ ] Kill-switch entendido?
[ ] Logs do provedor conhecidos?
```

### 3.4.3 Tor

Tor pode ser util em contexto jornalistico ou de alta sensibilidade, mas exige disciplina.

Cuidados:

- nao usar com conta pessoal;
- nao abrir documentos que identifiquem o caso;
- nao misturar identidades;
- entender que saida pode ser bloqueada por plataformas;
- respeitar leis e politicas aplicaveis.

### 3.4.4 Teste de vazamento basico

```bash
# Example: basic checks in an isolated lab (do not use personal accounts)
curl -s https://ifconfig.me
curl -s https://ipinfo.io/json | jq .
```

Use apenas para confirmar configuracao, nao como "prova de anonimato".

### 3.4.5 Horarios e padroes

Mesmo com IP diferente, padrao de horario pode correlacionar atividade.

Exemplo:

```text
Analista sempre consulta entre 09:00 e 09:15.
Ator observa logs e infere rotina.
Mitigacao: nao depender de horario fixo; reduzir interacao direta; agendar coleta por politica.
```

---

## 3.5 Navegador e fingerprinting

Navegadores revelam muito. A meta nao e "ser invisivel", mas reduzir identificacao acidental e manter ambientes separados.

### 3.5.1 Configuracao recomendada

```text
- perfil dedicado por caso;
- JavaScript minimo quando possivel;
- bloqueio de trackers;
- sem sync com conta pessoal;
- idioma/timezone consistentes com o contexto;
- extensoes essenciais e revisadas;
- atualizacoes controladas;
- downloads apenas na VM.
```

### 3.5.2 Extensoes uteis (com cautela)

| Categoria | Uso | Risco |
|---|---|---|
| Block de trackers | Reduz vazamento | Pode quebrar paginas |
| User-Agent control | Consistencia | Pode criar fingerprint raro |
| Container de cookies | Separar identidades | Configuracao errada mistura contextos |
| Screen spoofing | Reduz fingerprint | Pode ser detectado |

### 3.5.3 Consistencia e mais importante que excentricidade

Configuracoes muito raras podem chamar atencao.

```text
Ruim: User-Agent raro + timezone falso + idioma impossivel.
Bom: perfil coerente, simples e dedicado.
```

### 3.5.4 Exemplo de checklist de navegador

```text
[ ] Sem login pessoal
[ ] Sem historico misturado
[ ] Download directory = caso
[ ] Sem senhas salvas pessoais
[ ] Extensoes revisadas
[ ] Teste de IP/DNS realizado
[ ] Fechar perfil ao final
```

---

## 3.6 Identidades e contas de investigacao

Algumas fontes exigem login. Isso aumenta risco e exige politica.

### 3.6.1 Regra de ouro

Use conta dedicada, com finalidade documentada, e nunca use identidade de terceiro sem autorizacao.

### 3.6.2 Tipos de identidade

| Tipo | Uso aceitavel | Risco |
|---|---|---|
| Conta corporativa aprovada |fontes licenciadas | Atribuicao a organizacao |
| Conta de servico | automacao autorizada | Vazamento de credencial |
| Conta ficticia declarada | leitura publica, se permitido | ToS/limites |
| Conta de terceiro | somente com autorizacao | Alto |

### 3.6.3 Higiene de conta

```text
[ ] Email dedicado
[ ] MFA habilitado
[ ] Senha unica
[ ] Sem dados pessoais reais desnecessarios
[ ] Finalidade documentada
[ ] Data de expansao/renovacao
[ ] Responsavel definido
```

### 3.6.4 Cuidado com "burner accounts"

Contas descartaveis podem parecer solucao, mas:

- plataformas detectam e bloqueiam;
- podem exigir telefone;
- podem ser usadas por outras pessoas;
- podem gerar responsabilidade contratual.

Use apenas quando politica e finalidade permitirem.

---

## 3.7 Interacao com o alvo

A forma mais segura de coleta e nao interagir. Interacao pode revelar interesse.

### 3.7.1 Niveis de interacao

| Nivel | Exemplo | Risco |
|---|---|---|
| 0 | Consultar cache/arquivo | Muito baixo |
| 1 | Ler pagina publica | Baixo |
| 2 | Seguir/curtir/comentar | Medio |
| 3 | Enviar mensagem | Alto |
| 4 | Engenharia social | Fora do escopo etico |

### 3.7.2 Regra para redes sociais

Leia, nao interaja, salvo autorizacao especifica.

Interacoes podem:

- notificar o alvo;
- mudar o algoritmo;
- criar vinculo social;
- contaminar evidencia;
- gerar expectativa de resposta.

### 3.7.3 Exemplo de erro

```text
Errado: enviar mensagem para perfil suspeito perguntando "e voce o dono do dominio X?"
Certo: registrar que o perfil publicamente menciona o dominio X e atribuir confianca baixa/media.
```

### 3.7.4 Quando interacao e necessaria

Em casos autorizados de fraude/jornalismo, pode haver necessidade de contato. Nesse caso:

- obtenha aprovacao;
- use protocolo de entrevista;
- identifique-se conforme obrigacao legal/etica;
- registre a conversa;
- evite inducao ou mentira.

---

## 3.8 Protecao de evidencias

OPSEC tambem protege os dados coletados.

### 3.8.1 Controles basicos

```text
[ ] Diretorio do caso com permissao restrita
[ ] Disco criptografado
[ ] Hash de evidencias
[ ] Backup controlado
[ ] Sem sincronizacao automatica pessoal
[ ] Sem upload para servicos nao aprovados
[ ] Registro de acesso quando possivel
```

### 3.8.2 Exemplo de permissoes

```bash
# Example: restrict case folder
case_dir="$HOME/osint-lab/cases/CASE-2026-020"
chmod 700 "$case_dir"
find "$case_dir" -type f -exec chmod 600 {} \;
```

### 3.8.3 Criptografia de export

```bash
# Example: encrypt an evidence bundle
tar -czf evidence.tar.gz evidence/
gpg -c evidence.tar.gz
shred -u evidence.tar.gz
```

Ajuste ao fluxo aprovado pela organizacao.

### 3.8.4 Nao misture dados em nuvem pessoal

```text
Ruim: Google Drive pessoal com capturas do caso.
Bom: storage corporativo criptografado e controlado.
```

---

## 3.9 Ferramentas e supply chain

Ferramentas OSINT podem ser maliciosas, mal configuradas ou vazar consultas.

### 3.9.1 Antes de instalar

```text
[ ] Origem conhecida
[ ] Codigo revisado ou reputacao verificada
[ ] Permissoes minimas
[ ] Sem envio automatico de dados para terceiros
[ ] Versao registrada
[ ] Ambiente isolado
```

### 3.9.2 Registro de versao

```bash
# Example: record tool version
python3 --version > tool-versions.txt
curl --version | head -n 1 >> tool-versions.txt
dig -v 2>/dev/null | head -n 1 >> tool-versions.txt
```

### 3.9.3 Scripts de terceiros

Exemplo inseguro:

```bash
# Unsafe example: running unknown script from the internet
curl -s https://example.invalid/tool.sh | bash
```

Exemplo seguro:

```text
1. Baixar em ambiente isolado.
2. Inspecionar codigo.
3. Verificar hash/reputacao.
4. Executar em VM sem dados sensiveis.
```

### 3.9.4 API keys

- use chave por ambiente;
- nao commite em repositorio;
- rotacione;
- limite permissoes;
- registre uso;
- nao compartilhe no relatorio.

---

## 3.10 Higiene operacional por fase

### 3.10.1 Antes da coleta

```text
[ ] Revisar escopo e autorizacao
[ ] Criar caso e diretorios
[ ] Abrir VM/perfil dedicado
[ ] Verificar rede conforme politica
[ ] Revisar ferramentas e versoes
[ ] Definir convencao de naming de evidencias
```

### 3.10.2 Durante a coleta

```text
[ ] Registrar cada acao relevante
[ ] Nao interagir com alvo sem aprovacao
[ ] Salvar evidencia minima
[ ] Gerar hash
[ ] Anotar incertezas
[ ] Parar se houver sinal de impacto
```

### 3.10.3 Depois da coleta

```text
[ ] Fechar sessoes/perfil
[ ] Limpar downloads temporarios
[ ] Revisar logs
[ ] Classificar evidencias
[ ] Aplicar retencao
[ ] Atualizar diario de decisoes
```

### 3.10.4 Rotina diaria

```bash
# Example: housekeeping checklist output
date -u '+%Y-%m-%dT%H:%M:%SZ'
find "$HOME/osint-lab/tmp" -type f -mtime +7 -print
```

---

## 3.11 Sinais de atribuicao e resposta

Mesmo com cuidado, o alvo pode perceber atividade.

### 3.11.1 Sinais possiveis

- mensagem direta asking quem esta investigando;
- mudanca repentina de conteudo publico;
- bloqueio de IP/conta;
- posts provocativos em canais publicos;
- aumento de monitoramento da marca.

### 3.11.2 Resposta correta

```text
1. Parar interacao direta.
2. Preservar evidencias.
3. Notificar lider/responsavel.
4. Revisar logs para entender exposicao.
5. Ajustar plano com aprovacao.
```

### 3.11.3 Resposta incorreta

```text
Errado: confrontar o alvo, escalar interacao ou apagar logs.
Certo: documentar, preservar e escalar.
```

### 3.11.4 Seguranca pessoal

Se houver ameaca real:

- nao responda diretamente;
- preserve mensagens;
- acione canais corporativos/legais;
- se risco imediato, contate autoridades competentes.

---

## 3.12 OPSEC e relatorio final

Nem todo detalhe operacional deve entrar no relatorio.

### 3.12.1 Incluir

```text
- fontes publicas usadas
- data aproximada da coleta
- metodo geral
- limites
- confianca
```

### 3.12.2 Evitar incluir

```text
- credenciais de contas de investigacao
- detalhes de VPN/infraestrutura interna
- scripts sensiveis
- identificadores de contas dedicadas
- informacoes que permitam reproduzir abuso
```

### 3.12.3 Exemplo de redação segura

```text
"Consulta realizada por meio de fontes publicas tecnicas em ambiente isolado."
```

Em vez de:

```text
"Conta @xxx através da VPN y, perfil z, com script customizado."
```

---

## 3.13 Caso pratico: exposicao de marca com risco de retaliacao

### 3.13.1 Cenario

Uma empresa de tecnologia detectou campanha de phishing usando sua marca. O time pediu OSINT para mapear dominios e perfis publicos. Ha indicios de que os operadores monitoram menções.

### 3.13.2 Decisoes OPSEC

```yaml
risk_level: "medium-high"
collection_mode: "passive-first"
interaction: "none without approval"
browser: "dedicated profile"
network: "approved corporate vpn"
accounts: "none required initially"
evidence: "hashed daily"
reporting: "TLP:AMBER"
```

### 3.13.3 Execucao segura

```text
1. Consultar fontes tecnicas publicas sem acessar perfis suspeitos.
2. Registrar URLs sem clicar em links de phishing.
3. Usar screenshots de paginas publicas quando necessario, em VM.
4. Nao seguir, curtir ou comentar.
5. Reportar primeiro os dominios com evidencia mais forte.
```

### 3.13.4 Erros que seriam graves

```text
- clicar em link de phishing no navegador pessoal;
- abrir page em maquina com sessao corporativa logada;
- enviar mensagem para operador;
- baixar arquivo suspeito para area pessoal do disco;
- publicar lista em canal aberto sem TLP.
```

---

## 3.14 Checklist final de OPSEC

### 3.14.1 Antes

```text
[ ] Threat model minimo escrito
[ ] Ambiente separado
[ ] Contas revisadas
[ ] Rede conforme politica
[ ] Ferramentas verificadas
[ ] Escopo revisado
```

### 3.14.2 Durante

```text
[ ] Sem interacao nao autorizada
[ ] Logs registrados
[ ] Evidencias hasheadas
[ ] Dados pessoais minimizados
[ ] Sem upload externo
```

### 3.14.3 Depois

```text
[ ] Sessoes encerradas
[ ] Temporarios limpos
[ ] Relatorio revisado para nao vazar metodo sensivel
[ ] Acessos restritos
[ ] Retencao aplicada
```

---

## Exercicios

1. Escreva um threat model para um caso OSINT de exposicao corporativa.
2. Liste cinco artefatos que podem contaminar identidade pessoal e como separa-los.
3. Monte uma tabela comparando VPN, Tor e rede corporativa para um caso autorizado.
4. Crie um checklist de navegador dedicado.
5. Explique por que nao interagir com perfil suspeito e importante.
6. Documente uma resposta segura ao receber mensagem de alguém que percebeu a investigacao.
7. Revise um relatorio e remova detalhes operacionais sensiveis.
8. Crie uma rotina de higiene pos-coleta.

---

## Referencias

- NIST SP 800-53, AC family and operational controls (defensive context).
- MITRE ATT&CK Reconnaissance and OPSEC concepts.
- FIRST TLP.
- ENISA guidance on secure investigations.
- Vendor documentation for browsers, VPNs and isolation tooling.


---

## 3.15 OPSEC em ambientes corporativos

Muitas investigacoes OSINT ocorrem dentro de organizacoes. Nesse caso, OPSEC nao e apenas uma escolha individual: faz parte da governanca.

### 3.15.1 Responsabilidades da organizacao

A organizacao deve fornecer:

- politica de OSINT aprovada;
- lista de fontes permitidas;
- ambiente de trabalho isolado;
- controle de contas e credenciais;
- regras de retencao;
- canal de escalonamento;
- treinamento basico em privacidade.

O analista nao deve improvisar infraestrutura sensivel sem aprovacao.

### 3.15.2 Registro de atividade autorizada

```yaml
case_id: "CASE-2026-020"
analyst: "assigned-analyst"
authorization: "ticket SEC-220"
environment: "approved-osint-vm"
allowed_sources:
  - "public web"
  - "public technical sources"
prohibited:
  - "authentication attempts"
  - "active exploitation"
  - "private accounts"
```

### 3.15.3 Limites de observabilidade interna

Mesmo em ambiente corporativo, nem todos precisam ver todos os detalhes.

| Dado | Quem pode ver | Motivo |
|---|---|---|
| Nome do caso | Lider e analistas designados | Coordenacao |
| Fontes sensiveis | Lider e analista | Protecao da metodologia |
| Dados pessoais | Apenas com necessidade | Minimizacao |
| Relatorio final | Audiencia autorizada | Decisao |
| Credenciais de servico | Time de operacoes | Segredo |

### 3.15.4 Cuidado com ferrimentas SaaS

Ferramentas online podem registrar consultas do analista. Isso pode revelar escopo.

Antes de usar servico externo:

```text
[ ] O servico esta aprovado?
[ ] As consultas ficam em logs do fornecedor?
[ ] Existe modo privado?
[ ] Os dados sao retidos?
[ ] Ha risco de vazamento do caso?
[ ] A licenca permite o uso pretendido?
```

### 3.15.5 Exemplo de erro corporativo

```text
Errado: colar lista de alvos em ferramenta online nao aprovada.
Certo: usar ferramenta aprovada, minimizar consultas e registrar uso.
```

---

## 3.16 Privacidade do proprio analista

OPSEC tambem protege o analista contra exposicao involuntaria.

### 3.16.1 Redes sociais pessoais

Mesmo que voce nao esteja investigando pessoas, seu perfil pessoal pode ser usado para inferir contexto profissional.

Revise:

- postagens sobre trabalho;
- fotos com crachas;
- localizacao automatica;
- lista de conexoes;
- participacao em grupos;
- respostas em forums;
- repositorios publicos com email pessoal.

### 3.16.2 Exposicao por repositorios

Exemplo de risco:

```text
Repositorio pessoal com README contendo email corporativo e horarios de trabalho.
```

Mitigacao:

```text
- separar identidade pessoal e profissional;
- nao publicar horarios fixos;
- revisar commits e metadados;
- evitar tokens em codigo;
- usar aliases de email quando apropriado.
```

### 3.16.3 Seguranca fisica

Casos sensiveis podem gerar risco fisico.

Medidas basicas:

```text
[ ] Nao exibir relatorio em local publico
[ ] Bloquear tela ao sair
[ ] Nao discutir caso em areas abertas
[ ] Proteger notebooks
[ ] Evitar impressao desnecessaria
```

---

## 3.17 Erros comuns de OPSEC em OSINT

### 3.17.1 Namespace de erro

| Erro | Consequencia | Correcao |
|---|---|---|
| Usar navegador pessoal | Contaminacao de identidade | Perfil dedicado |
| Clicar em links de phishing | Comprometimento | Visualizar em ambiente isolado |
| Interagir com alvo | Atribuicao/contaminacao | Leitura passiva |
| Salvar evidencia em nuvem pessoal | Vazamento | Storage aprovado |
| Rodar script desconhecido | Malware/supply chain | Revisar e isolar |
| Compartilhar relatorio sem TLP | Divulgacao indevida | Definir TLP |
| Anotar tudo em texto solto | Perda de rastreabilidade | Estrutura de caso |

### 3.17.2 Exemplo de correcao de fluxo

Fluxo inseguro:

```text
1. Abrir link suspeito no navegador principal.
2. Salvar PDF na Downloads.
3. Mandar por email pessoal para colega.
4. Escrever conclusoes no chat.
```

Fluxo seguro:

```text
1. Abrir URL em VM isolada, sem login.
2. Salvar artefato no diretorio do caso.
3. Gerar hash e registrar origem.
4. Compartilhar por canal aprovado com TLP.
5. Registrar decisao no diario do caso.
```

---

## 3.18 OPSEC e qualidade da analise

OPSEC nao pode substituir metodo. Um analista bem isolado pode ainda chegar a conclusao errada.

### 3.18.1 Regras de equilibrio

```text
- Menos interacao = menos risco, mas menos contexto.
- Mais fontes = mais contexto, mas mais exposicao/ sobrecoleta.
- Mais anonimato = mais complexidade operacional.
- Mais automacao = mais escala, mas mais erro systematico.
```

Decida com base no PIR e no risco do caso.

### 3.18.2 Exemplo de decisao equilibrada

```text
PIR: verificar se dominio suspeito esta associado a campanha de phishing.
Acao escolhida: consultar fontes passivas e pagina publica em VM; nao enviar emails; nao clicar em links de login.
Risco reduzido: baixo.
Qualidade: suficiente para classificar dominio como suspeito com confianca media/alta.
```

---

## 3.19 Checklist mestre de OPSEC

Use este checklist antes de concluir qualquer fase sensivel.

```text
[ ] Objetivo e autorizacao revisados
[ ] Escopo nao foi expandido sem aprovacao
[ ] Ambiente isolado em uso
[ ] Identidades separadas
[ ] Sem manipulacao de contas de terceiros
[ ] Sem interacao direta com alvo
[ ] Logs e evidencias preservados
[ ] Dados pessoais minimizados
[ ] Ferramentas revisadas
[ ] Rede conforme politica
[ ] Relatorio sem detalhes operacionais desnecessarios
[ ] TLP definido
```

---

## Exercicios complementares

1. Reescreva um fluxo inseguro de coleta usando VM, perfil dedicado e log de evidencias.
2. Classifique acoes por nivel de interacao (0 a 4) e justifique os limites.
3. Escreva uma politica curta de uso de contas de investigacao.
4. Monte uma matriz de risco para analista, caso e organizacao.
5. Revise um relatorio hipotetico removendo detalhes que poderiam revelar metodo sensivel.
6. Descreva uma resposta segura a tentativa de identificacao do analista.

---

## Referencias complementares

- NIST SP 800-53, AC family and operational controls.
- MITRE ATT&CK Reconnaissance tactics.
- FIRST TLP.
- ENISA secure investigation guidance.
- Vendor documentation for browser isolation, VPN and endpoint hardening.
