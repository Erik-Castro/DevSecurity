---
layout: default
title: "10-imagens-video-geolocalizacao"
---

# Capitulo 10 — Imagens, Video e Geolocalizacao

## Objetivos de Aprendizado

Ao final deste capitulo, voce sera capaz de:

- Definir IMINT, GEOINT e chronolocation e explicar onde cada um ajuda em OSINT defensivo.
- Extrair e interpretar metadados de imagem com exiftool sem expor informacao sensivel.
- Sanitizar metadados de arquivos proprios antes de publica-los.
- Conduzir busca reversa de imagem de forma responsavel, com foco em contexto publico e nao em pessoas privadas.
- Observar pistas visuais em cenas publicas e formar hipoteses com confianca explicita.
- Usar sombras, clima e horarios para estimar contexto temporal com cautela.
- Reconhecer formas comuns de manipulacao e entender os limites das ferramentas de analise.
- Explicar o que e deepfake/sintetico e por que indicadores visuais nao sao prova.
- Extrair quadros e metadados de video com ffmpeg/ffprobe em ambiente isolado.
- Aplicar limites eticos, legais e de cadeia de custodia a qualquer analise de midia.

---

## 10.1 Por que imagens e video importam em OSINT

Imagens e videos estao entre as fontes abertas mais comuns e mais mal interpretadas. Uma foto publicada pode carregar metadados, contexto geografico, pistas temporais e sinais de manipulacao. Ao mesmo tempo, pode estar fora de contexto, recortada, republicada anos depois ou gerada por maquina.

O valor de uma imagem em OSINT nao esta no que ela "parece mostrar", mas no que se consegue **verificar** com rastreabilidade.

### 10.1.1 Termos fundamentais

| Termo | Significado | Uso tipico neste capitulo |
|---|---|---|
| IMINT | Inteligencia baseada em imagens | Analisar conteudo visual de foto/video publico |
| GEOINT | Inteligencia geoespacial | correlacionar cena publica com mapas e pontos conhecidos |
| Chronolocation | Estimativa de data/hora de uma cena | Usar sombra, clima e timestamp publicado |
| EXIF | Metadados embedados em arquivos de imagem | Autor, camera, data, GPS (quando presente) |
| Reverse image search | Busca por similaridade visual | Encontrar publicacoes anteriores de uma imagem |
| Recontextualizacao | Reuso de imagem em contexto diferente | Erro comum de interpretacao |
| Proveniencia | Historico documentado de origem e alteracoes | Base para confianca |

### 10.1.2 O que este capitulo faz e o que nao faz

```text
Faz:
- verificar origem e contexto de cena publica;
- ler e remover metadados de arquivos proprios;
- correlacionar sinais visuais com fontes publicas;
- documentar confianca e incerteza.

Nao faz:
- localizar ou seguir pessoas privadas;
- identificar individuos em multidao por face;
- vigilar residencia, rotina ou deslocamento de pessoa;
- expor dados de vitimas ou menores de idade;
- transformar suposicao visual em acusacao.
```

### 10.1.3 Fontes de midia e risco associado

| Fonte | Valor | Risco principal | Controle |
|---|---|---|---|
| Site institucional publico | Alto, contexto oficial | Imagem desatualizada | Registrar data da pagina |
| Rede social publica | Medio, contexto social | Posting antigo repostado como recente | Buscar origem mais antiga |
| Upload de usuario em evento publico | Alto, multiplas angles | Dados pessoais de terceiros | Mascarar rostos quando irrelevante |
| Arquivo historico publico | Medio | Perda de metadados em conversao | Usar copia original quando possivel |
| Midia de imprensa | Medio/alto | Editoracao e recorte | Comparar com fonte primaria |
| Midia sintetica | Baixo ate verificacao | Manipulacao deliberada | Checar proveniencia e contexto |

---

## 10.2 Metadados de imagem (EXIF)

EXIF e um conjunto de tags guardadas dentro do arquivo. Campos comuns incluem fabricante da camera, modelo, data de captura, configuracoes de exposicao e, em alguns casos, coordenadas GPS. Metadados ajudam a entender uma imagem, mas tambem podem vazar informacao indesejada.

### 10.2.1 Tags mais relevantes

| Tag | Exemplo | Utilidade | Risco de privacidade |
|---|---|---|---|
| `Make` / `Model` | `ExampleCam`, `Model X` | Identificar equipamento | Baixo |
| `DateTimeOriginal` | `2026:12:18 10:15:00` | Data de captura | Medio |
| `CreateDate` | `2026:12:18 10:15:00` | Data de criacao do arquivo | Medio |
| `OffsetTime` | `-03:00` | Fuso horario | Medio |
| `GPSLatitude` / `GPSLongitude` | `-23.55`, `-46.63` | Local da captura | Alto |
| `Artist` / `Copyright` | Nome do autor | Atribuicao | Alto se pessoa privada |
| `Software` | Nome do editor | Cadeia de edicao | Baixo/medio |
| `ImageDescription` | Texto livre | Contexto | Pode conter dados internos |

Nem toda imagem tem GPS. Plataformas sociais frequentemente removem metadados no upload. Ausencia de GPS nao prova que a imagem nunca teve localizacao.

### 10.2.2 Leitura segura com exiftool

Use sempre uma copia de trabalho em VM isolada. Nao abra arquivo desconhecido em editor desktop na maquina pessoal.

```bash
# Example: read all metadata groups from a local evidence copy
exiftool -a -u -g1 EV-2026-0101.jpg
```

```bash
# Example: show only date/time-related tags
exiftool -DateTimeOriginal -CreateDate -ModifyDate -OffsetTime EV-2026-0101.jpg
```

```bash
# Example: show only GPS tags, if present
exiftool -GPS:all EV-2026-0101.jpg
```

```bash
# Example: write a compact JSON summary for the case log
exiftool -j -DateTimeOriginal -OffsetTime -GPSLatitude -GPSLongitude \
  EV-2026-0101.jpg > ../exports/EV-2026-0101-exif.json
```

### 10.2.3 Interpretacao correta de datas

Data de captura, data de criacao e data de publicacao sao conceitos diferentes.

```text
DateTimeOriginal: quando a imagem foi capturada (se o relogio do dispositivo estava certo).
ModifyDate: quando o arquivo foi modificado (pode ser edicao ou copia).
Upload timestamp: quando a plataforma recebeu o arquivo.
Publication timestamp: quando o texto foi publicado junto da imagem.
```

```bash
# Example: normalize a timestamp found in metadata to UTC
date -d "2026-12-18 10:15:00 -0300" -u '+%Y-%m-%dT%H:%M:%SZ'
```

Sempre registre o fuso. Um mesmo instante pode aparecer como dia diferente em fusos diferentes.

### 10.2.4 Sanitizacao defensiva de arquivos proprios

Antes de publicar imagem institucional, remova metadados desnecessarios. Essa e uma acao de reducao de exposicao, nao de ocultacao maliciosa.

```bash
# Example: create a metadata-free copy for publication
exiftool -all= EV-2026-0101.jpg -o EV-2026-0101_public.jpg
```

```bash
# Example: confirm the sanitized copy has no GPS tags
exiftool -GPS:all EV-2026-0101_public.jpg
```

```bash
# Example: re-hash both original and sanitized copies for the evidence log
sha256sum EV-2026-0101.jpg EV-2026-0101_public.jpg >> ../logs/evidence.sha256
```

Regra pratica: guarde o original no cofre de evidencias; publique apenas a copia sanitizada.

### 10.2.5 Exemplo seguro e inseguro

```bash
# Safe example: inspect metadata in an isolated analysis VM
exiftool -a -u -g1 suspicious_image.jpg
```

```bash
# Unsafe example: opening an unknown image in a personal photo application
xdg-open suspicious_image.jpg
```

O risco no exemplo inseguro nao e apenas o metadado. Ferramentas ricas podem interpretar campos e abrir recursos externos. Ambiente isolado reduz esse risco.

---

## 10.3 Busca reversa de imagem

Busca reversa compara uma imagem com imagens indexadas e retorna semelhantes. E util para encontrar a publicacao mais antiga de uma imagem, descobrir contexto e detectar reuso.

### 10.3.1 Fluxo responsavel

```text
1. Definir PIR: "qual e a publicacao mais antiga desta imagem de evento publico?"
2. Trabalhar com copia sanitizada quando a imagem contiver dados de terceiros.
3. Buscar por similaridade em fontes publicas.
4. Abrir apenas paginas publicas relevantes; nao interagir com perfis privados.
5. Registrar URL, data do resultado e confianca.
6. Comparar contexto das publicacoes encontradas.
7. Concluir com nivel de confianca explicito.
```

### 10.3.2 Ferramentas e finalidades

| Ferramenta | Uso principal | Limitacao |
|---|---|---|
| Google Images | Similaridade e paginas indexadas | Resultados variam por regiao |
| Bing Visual Search | Busca visual e paginas relacionadas | Cobertura diferente |
| TinEye | Rastrear reuso e versoes antigas | Base propriedade privada |
| Yandex Images | Similaridade visual ampla | Interface/idioma |
| Arquivo historico publico | Versoes antigas de paginas | Cobertura parcial |

Nomes de ferramentas sao referencias de categoria. Use apenas serviços permitidos pela politica da sua organizacao e respeite termos e limites de uso.

### 10.3.3 O que a busca reversa NAO faz

```text
- Nao prova autoria.
- Nao identifica pessoa em foto de multidao.
- Nao prova que a imagem e autentica.
- Nao substitui verificacao de contexto.
- Nao autoriza contato ou monitoramento de pessoa retratada.
```

### 10.3.4 Exemplo de registro de busca

```yaml
evidence_id: "EV-2026-0102"
case_id: "CASE-2026-OSINT-010"
source_type: "reverse-image-search"
query_image: "EV-2026-0101_public.jpg"
service: "public visual search provider"
collected_at: "2026-12-18T14:20:00Z"
oldest_match_url: "https://example-news.example/public-event-gallery"
oldest_match_date: "2026-12-15"
result_summary: "Image appears in a public event gallery three days before repost."
confidence: "medium"
pii_present: false
notes: "No individual identification attempted. Faces masked in working copy."
```

### 10.3.5 Caso de falso positivo

```text
Imagem encontrada em duas paginas diferentes.
Interpretacao apressada: "mesmo evento, mesma origem".
Avaliacao correta:
- uma pagina e galeria oficial do evento;
- outra e blog que reutilizou a imagem com legenda diferente;
- data do blog e posterior;
- confianca sobre a origem: media;
- confianca sobre a legenda do blog: baixa.
```

Correlacao visual exige comparacao de contexto, nao apenas de pixels.

---

## 10.4 GEOINT basico de cenas publicas

GEOINT em OSINT etico trabalha com **cenas publicas**: eventos, paisagens urbanas, infraestrutura visivel em espaço publico e monumentos. O objetivo e entender o contexto da cena, nao localizar pessoas.

### 10.4.1 Escopo permitido

```text
Permitido:
- verificar em qual cidade/publico ocorreu evento divulgado;
- comparar praca, fachada ou placa visivel com mapa publico;
- confirmar que foto antiga corresponde a local conhecido.

Nao permitido:
- determinar onde uma pessoa privada mora ou trabalha;
- seguir deslocamentos de individuo a partir de fotos;
- usar reflexos para identificar vitima ou menor;
- publicar endereco residencial obtido por inferencia visual.
```

### 10.4.2 Pistas visuais comuns

| Pista | O que pode indicar | Cuidado |
|---|---|---|
| Placa com nome de rua | Localidade | Pode ser placa decorativa ou antiga |
| Idioma e escrita | Regiao linguistica | Multiplas linguas coexistem |
| Estilo arquitetonico | Contexto urbano | Generico em muitas cidades |
| Sinalizacao de transito | Pais ou municipio | Regras variam por estado |
| Vegetacao | Clima/estacao | Pode ser plantio ornamental |
| Postes e fios | Padrao de infraestrutura | Mudancas ao longo do tempo |
| Logos em fachada | Negocio/publico | Pode ser franquia em varias cidades |
| Iluminacao publica | Tipo de via | Similar em varias regioes |

### 10.4.3 Metodo de cuatro passos

```text
1. Observar: listar apenas o que esta visivel, sem interpretar.
2. Hipotesizar: formar explicacoes alternativas para as pistas.
3. Corroborar: comparar com mapas publicos e outras fotos do mesmo local.
4. Concluir: atribuir confianca e descrever incerteza.
```

Exemplo:

```text
Observacao: placa legivel com nome de praca; predio com fachada semicircular.
Hipoteses:
  H1: praca no centro da cidade A.
  H2: praca com mesmo nome em cidade B.
Corroboracao:
  - mapa publico da cidade A mostra fachada semicircular na praca;
  - fotos publicas da cidade B mostram fachada retilinea.
Conclusao: H1 mais provavel; confianca media-alta; nao identificar pessoas na imagem.
```

### 10.4.4 Fontes cartograficas publicas

| Fonte | Tipo | Uso |
|---|---|---|
| OpenStreetMap | Mapa colaborativo aberto | Ruas, pontos de interesse |
| Geoportal governamental | Dado oficial publico | Limites, relevo, enderecos |
| Imagens de satelite publicas | Visual aereo | Comparacao de layout |
| Fototecas municipais | Acervo publico | Mudancas urbanas |
| Street view publico | Imagem de via publica | Conferencia de fachada |

Antes de usar qualquer servico, verifique licenca, termos e restricoes de uso. Dados publicos podem ter limites de redistribuicao.

### 10.4.5 Erros tipicos de GEOINT

```text
- Confiar em uma unica placa sem conferir.
- Ignorar que o mesmo nome aparece em varias cidades.
- Usar foto atual para interpretar cena antiga.
- Tratar semelhanca arquitetonica como confirmacao.
- Extrapolar de local publico para residencia de pessoa.
```

---

## 10.5 Chronolocation basico

Chronolocation e a estimativa de **quando** uma cena ocorreu. Em defesa e verificacao, isso ajuda a distinguir imagem recente de republicacao antiga.

### 10.5.1 Fontes de informacao temporal

| Fonte | Confiabilidade | Observacao |
|---|---|---|
| `DateTimeOriginal` | Media | Depende do relogio do dispositivo |
| Timestamp da plataforma | Media | Pode ser data de upload, nao de captura |
| Texto da publicacao | Media | Pode citar data explicitamente |
| Sombra e posicao do sol | Baixa a media | Exige latitude aproximada e estacao |
| Clima e estacao | Baixa | Mudancas rapidas e regiao especifica |
| Eventos conhecidos | Media a alta | Confirmacao por como noticias |
| Objetos sazonais | Baixa | Decoracoes podem ser reutilizadas |

### 10.5.2 Sombras e sol (conceito)

Sombras indicam direcao e altura do sol, que variam com latitude, estacao e hora do dia. Em cena urbana, predios e arvores dificultam a leitura.

```text
Passos seguros:
1. Identificar sombra projetada por objeto conhecido (poste, arvore, pessoa).
2. Observar direcao e comprimento relativo.
3. Formar hipoteses amplas ("manha" ou "tarde"), nao hora exata.
4. Cruzar com dados de evento e publicacao.
5. Registrar incerteza.
```

Nunca use sombra isolada para afirmar hora precisa. A latitude da cena pode ser desconhecida e o terreno pode inclinar.

### 10.5.3 Clima, estacao e vegetacao

```text
Exemplo hipotetico:
- arvores de folha caduca sem folhas;
- pessoas com casaco;
- ceu nublado.

Hipoteses: outono/inverno em clima temperado, ou dia frio em regiao de altitude.
Conclusao segura: "cena compativel com periodo frio", nao "data exata".
```

### 10.5.4 Fuso horario e formatos

```bash
# Example: convert a local timestamp to UTC and to another zone
date -d "2026-12-18 23:30 -0300" -u '+%Y-%m-%dT%H:%M:%SZ'
TZ="America/Sao_Paulo" date -d "2026-12-19T02:30:00Z" '+%Y-%m-%d %H:%M %Z'
```

Padronize registros em UTC e mantenha o fuso original quando ele for relevante.

### 10.5.5 Matriz de confianca temporal

| Evidencia | Nivel resultante |
|---|---|
| Apenas metadado EXIF sem corroboracao | Baixo |
| Metadado + timestamp da plataforma coerentes | Medio |
| Metadado + timestamp + noticia do evento | Medio-alto |
| Multiplas fontes independentes com mesma data | Alto |
| Evidencia contraditoria relevante | Rebaixar para nao confirmado |

---

## 10.6 Sinais, placas e contexto

Elementos visuais ajudam a ancorar uma cena, mas devem ser tratados como pistas, nao como prova isolada.

### 10.6.1 Texto visivel

```text
Exemplos uteis:
- nome de praca em placa publica;
- letreiro de estacao de transporte;
- faixa de evento com data impressa;
- placa de identificacao de orgao publico.

Exemplos a evitar:
- nome em cracha de pessoa privada;
- documento particular lido por reflexo;
- placa de veiculo usada para identificar individuo;
- endereco residencial inferido de correspondencia.
```

### 10.6.2 Sinais de infraestrutura

| Sinal | Valor para contexto publico | Limite etico |
|---|---|---|
| Torre de telecomunicacoes | Tipo de area (urbana/rural) | Nao mapear alvo de ataque |
| Linhas de transmissao | Corredor de infraestrutura | Nao detalhar vulnerabilidade |
| Sinalizacao viaria | Jurisdicao provavel | Nao usar para perseguir pessoa |
| Iluminacao de via | Tipo de logradouro | Evitar inferencia sobre residencia |
| Transporte publico | Rede e localidade | Nao seguir individuo filmado |

O objetivo e descrever contexto da cena, nao produzir inventario exploravel de alvos.

### 10.6.3 Exemplo de tabela de observacoes

```yaml
scene_id: "SCN-2026-003"
visible_text:
  - value: "Praca Central"
    source: "street sign"
    confidence: "high"
  - value: "Estacao Linha 2"
    source: "station sign"
    confidence: "medium"
infrastructure:
  - type: "overhead power lines"
    interpretation: "urban corridor"
    confidence: "low"
excluded:
  - "badge text on attendee (private individual)"
  - "vehicle plate (not relevant to PIR)"
```

---

## 10.7 Verificacao de manipulacao

Manipulacao pode ser simples (recorte) ou sofisticada (composicao). A analise tecnica ajuda a levantar duvidas, raramente prova autoria.

### 10.7.1 Tipos comuns

| Tipo | Descricao | Sinal possivel |
|---|---|---|
| Recorte | Remocao de areas da imagem | Bordas inconsistentes, perda de contexto |
| Colagem | Insercao de elemento de outra imagem | Iluminacao/sombra diferente |
| Recompressao | Salvamento repetido | Padrao de compressao alterado |
| Edicao de cor | Ajuste de tonalidade | Histograma incomum |
| Recontextualizacao | Imagem real com legenda falsa | Publicacao anterior com outro contexto |
| Sintetico | Geracao/alteracao por IA | Artefatos e proveniencia ausente |

Recontextualizacao e, em geral, o erro mais comum e o mais dificil de detectar por ferramenta. A melhor defesa e buscar a publicacao mais antiga.

### 10.7.2 Analise de erro de compressao (ELA)

ELA recomprime a imagem e destaca diferencas. Areas alteradas podem apresentar erro diferente. Isso e uma **pista**, nao prova.

```bash
# Example: recompress a working copy at a fixed quality for comparison
convert EV-2026-0101_public.jpg -quality 95 /tmp/ela_recompress.jpg
```

```bash
# Example: compute a visual difference map (conceptual, run in isolated VM)
compare -metric AE EV-2026-0101_public.jpg /tmp/ela_recompress.jpg /tmp/ela_diff.png 2> /tmp/ela_metric.txt
```

```text
Limitacoes do ELA:
- diferentes editores produzem padroes diferentes;
- recorte e redimensionamento alteram toda a imagem;
- imagens nativas de celular ja tem compressao complexa;
- resultados podem ser interpretados de formas contradictorias.
```

### 10.7.3 Consistencia de luz e sombra

```text
Verificacoes basicas:
- direcao de sombra de objetos proximos e coerente?
- reflexos em superficies combinam com a cena?
- contraste do objeto inserido combina com o fundo?
- nitidez e nivel de ruido sao similares?
```

Exemplo hipotetico: pessoa em primeiro plano com sombra projetada para a esquerda, enquanto arvores ao fundo projetam sombra para a direita. Isso levanta duvida, mas pode ser explicado por luz artificial. Registre como "indicio", nao "prova".

### 10.7.4 Ferramentas e papéis

| Ferramenta | Funcao | Papel na conclusao |
|---|---|---|
| exiftool | Metadados | Contexto, nao autenticidade |
| ImageMagick | Recompressao/diferenca | Pista tecnica |
| ffmpeg | Quadro a quadro | Consistencia temporal |
| Busca reversa | Origem da imagem | Contexto, em geral o melhor caminho |
| Analise manual | Luz, sombra, perspectiva | Hipoteses |

```text
Regra: nenhuma ferramenta isolada transforma imagem suspeita em imagem falsa confirmada.
```

---

## 10.8 Deepfakes e conteudo sintetico

Conteudo sintetico pode ser imagem, video ou audio gerado/alterado por modelos de aprendizado de maquina. O objetivo defensivo e **avaliar proveniencia e contexto**, nao "detectar deepfake com certeza".

### 10.8.1 Categorias

| Categoria | Exemplo | Risco |
|---|---|---|
| Geracao completa | Pessoa ficticia em foto | Falsa atribuicao de evento |
| Substituicao facial | Video com rosto trocado | Desinformacao |
| Clonagem de voz | Audio sintetico | Fraude por imitacao |
| Edicao local | Objeto inserido ou removido | Mudanca de contexto |

### 10.8.2 Indicadores (com cautela)

```text
Possiveis sinais:
- inconsistencia em bordas de rosto/maos;
- piscadas ou movimentos irregulares;
- reflexos e oclusoes incomuns;
- textura de pele excessivamente lisa;
- audio dessincronizado;
- ausencia de registro de proveniencia.

Limitacoes criticas:
- modelos melhoram rapidamente;
- compressao pode esconder artefatos;
- imagens reais podem parecer "estranhas";
- acusar alguem sem evidencia causa dano real.
```

### 10.8.3 Proveniencia (C2PA / Content Credentials)

Proveniencia registra quem criou ou editou um arquivo e quais etapas ocorreram. A presenca de informacao de proveniencia e util; a ausencia nao prova falsificacao.

```text
Como usar:
1. Verificar se a plataforma preserva Content Credentials.
2. Registrar o que o resultado diz (criador, editor, data).
3. Comparar com a cadeia de publicacao observada.
4. Nao concluir "falso" apenas porque nao ha proveniencia.
```

### 10.8.4 Postura defensiva

```text
Acoes corretas:
- classificar como "inconclusivo" quando nao ha corroboracao;
- buscar fontes independentes do mesmo evento;
- explicar incerteza no relatorio;
- evitar republicar conteuto potencialmente sintetico sem contexto.

Acoes incorretas:
- acusar pessoa especifica com base em "parece deepfake";
- usar ferramenta unica como oraculo;
- amplificar conteudo duvidoso para "testar" reacao;
- expor terceiros envolvidos sem necessidade.
```

---

## 10.9 Video em OSINT

Video exige cuidado extra: e maior, pode conter audio com dados pessoais e e facilmente recortado. Trabalhe com copias e registre timestamps.

### 10.9.1 Metadados de container

```bash
# Example: show container and stream metadata
ffprobe -v error -show_format -show_streams EV-2026-0103.mp4 > ../exports/EV-2026-0103-ffprobe.json
```

```bash
# Example: show only basic format fields
ffprobe -v error -show_entries format=filename,duration,format_name,creation_time \
  -of default=noprint_wrappers=1 EV-2026-0103.mp4
```

### 10.9.2 Extracao de quadros

```bash
# Example: extract one frame per second into a dedicated folder (isolated VM)
mkdir -p /tmp/frames_case010
ffmpeg -nostdin -i EV-2026-0103.mp4 -vf fps=1 /tmp/frames_case010/frame_%04d.png
```

```bash
# Example: extract a single frame at a given timestamp
ffmpeg -nostdin -ss 00:02:15 -i EV-2026-0103.mp4 -frames:v 1 /tmp/frame_0215.png
```

### 10.9.3 Analise quadro a quadro

```text
Checklist de video:
- ha cortes bruscos que indicam edicao?
- iluminacao muda sem explicacao?
- o mesmo plano reaparece com angulo diferente?
- ha texto/legenda sobreposto que pode alterar contexto?
- audio contem dados pessoais nao necessarios?
- o arquivo e o original ou uma reexportacao?
```

### 10.9.4 Audio e limites

Audio de fonte publica pode ser observado em contexto de verificacao. Nao intercepte comunicacoes privadas, nao grave conversas onde nao ha autorizacao e nao use voz sintetica para enganar terceiros.

```text
Permitido: ouvir audio de video publico para verificar contexto do evento.
Nao permitido: interceptar chamada, burlar autenticacao por voz ou clonar voz para fraude.
```

---

## 10.10 Limites eticos e legais

### 10.10.1 Regra de ouro para geolocalizacao

```text
Localizar cenas publicas e aceitavel quando serve a verificacao de fato.
Localizar pessoas privadas e monitorar sua rotina nao e OSINT etico.
Se a pergunta exige seguir, vigiar ou expor individuo, pare e reformule o PIR.
```

### 10.10.2 Situacoes que exigem parada imediata

| Situacao | Acao |
|---|---|
| Pedido para achar endereco de pessoa | Recusar; oferecer alternativa defensiva |
| Imagem de menor de idade em contexto sensivel | Nao analisar detalhes; escalar |
| Evidencia de vitima de violencia | Parar e seguir protocolo institutional |
| Solicitacao de identificacao facial de multidao | Recusar |
| Metadado GPS de pessoa privada | Nao registrar/publicar; minimizar |

### 10.10.3 Direito de imagem e protecao de dados

Mesmo foto publica envolve direitos. LGPD e GDPR tratam imagem como dado pessoal quando identifica alguem. Direito de imagem e normas civis tambem podem limitar uso comercial ou publicacao.

```text
Antes de publicar relatorio com imagens:
- a pessoa e relevante para o fato verificado?
- e possivel mascarar rosto sem perder valor probatorio?
- ha base legal e autorizacao interna?
- o texto evita inferencias sobre vida privada?
- o prazo de retencao esta definido?
```

### 10.10.4 Modelo de recusa responsavel

```text
"Nao posso ajudar a identificar ou localizar uma pessoa privada a partir de fotos.
Posso ajudar a verificar se uma imagem de evento publico foi republicada fora de
contexto e produzir um relatorio com fontes e nivel de confianca."
```

---

## 10.11 Cadeia de custodia para midia

Cadeia de custodia e a trilha que mostra de onde veio o artefato, quem manuseou e como foi preservado.

### 10.11.1 Sequencia minima

```text
Recebimento -> Copia de trabalho -> Hash -> Log de analise -> Exportacao -> Armazenamento -> Acesso controlado
```

### 10.11.2 Nao altere o original

```bash
# Example: create a working copy and keep the original untouched
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-OSINT-010"
cp EV-2026-0101.jpg "$CASE_DIR/evidence/EV-2026-0101_original.jpg"
sha256sum "$CASE_DIR/evidence/EV-2026-0101_original.jpg" >> "$CASE_DIR/logs/evidence.sha256"
```

### 10.11.3 Registro de manipulacao

```yaml
evidence_id: "EV-2026-0101"
original_hash_sha256: "replace-with-hash"
working_copy: "EV-2026-0101_public.jpg"
transformations:
  - action: "metadata stripped"
    tool: "exiftool -all="
    timestamp: "2026-12-18T15:00:00Z"
    operator: "analyst-name"
  - action: "frame extracted"
    tool: "ffmpeg"
    timestamp: "2026-12-18T15:10:00Z"
storage: "encrypted case folder"
access: "analyst and assigned reviewer only"
retention_days: 30
```

### 10.11.4 Template de evidencia de midia

```yaml
evidence_id: "EV-2026-0104"
case_id: "CASE-2026-OSINT-010"
collected_at: "2026-12-18T16:00:00Z"
collector: "analyst-name"
source_type: "public-web"
source_url: "https://example-event.example/gallery"
media_type: "image"
method: "manual download from public gallery"
hash_sha256: "replace-with-hash"
metadata_summary: "No GPS tags; DateTimeOriginal present."
confidence: "medium"
pii_present: true
pii_handling: "faces masked in working copy"
legal_basis: "authorized verification of public event"
notes: "Original preserved; derived copies logged."
```

---

## 10.12 Caso hipotetico autorizado

### 10.12.1 Cenario

Uma equipe de comunicação institucional recebeu uma foto que circula em canais publicos, atribuida a um evento realizado na semana anterior. O pedido e verificar se a imagem corresponde ao evento, sem identificar participantes privados.

### 10.12.2 Declaracao

```yaml
case_id: "CASE-2026-OSINT-010"
objective: "Verify whether a public image belongs to a documented public event"
authorized_by: "internal communications ticket COM-2026-044"
scope:
  - "public image"
  - "public event gallery"
  - "public maps"
out_of_scope:
  - "identifying private attendees"
  - "social media private messages"
  - "residential location of any person"
constraints:
  - "no face recognition"
  - "no contact with individuals"
  - "no publication of personal data"
```

### 10.12.3 PIRs

```text
PIR-1: Which metadata is present in the image?
PIR-2: Does the image appear in earlier public publications?
PIR-3: Are visible landmarks consistent with the documented venue?
PIR-4: Is the claimed date compatible with available temporal evidence?
```

### 10.12.4 Execucao resumida

```bash
# Example: case setup
CASE_DIR="$HOME/osint-lab/cases/CASE-2026-OSINT-010"
mkdir -p "$CASE_DIR"/{evidence,logs,notes,exports,reports,screenshots}

# Example: metadata read and logging
{
  echo "===== $(date -Iseconds) exiftool ====="
  exiftool -a -u -g1 "$CASE_DIR/evidence/EV-2026-0101_original.jpg"
} >> "$CASE_DIR/logs/collection.log"

# Example: sanitized working copy
exiftool -all= "$CASE_DIR/evidence/EV-2026-0101_original.jpg" \
  -o "$CASE_DIR/evidence/EV-2026-0101_public.jpg"
```

### 10.12.5 Achados hipoteticos

```yaml
- finding: "Image contains DateTimeOriginal but no GPS tags"
  confidence: "high"
  implication: "Date is a clue, not proof of event location."

- finding: "Older public gallery shows the same landmark and backdrop"
  confidence: "medium"
  implication: "Venue hypothesis supported; attendee identities not analyzed."

- finding: "Claimed date conflicts with metadata by two days"
  confidence: "medium"
  implication: "Possible repost delay or incorrect clock; not resolved."
```

### 10.12.6 Conclusao responsavel

```text
Conclusao: a imagem e compativel com o local do evento, mas a data exata nao
pode ser confirmada com as fontes disponiveis. Nenhuma pessoa privada foi
identificada. O relatorio classifica o achado como "inconclusivo quanto a data"
e reporta apenas o que foi observado.
```

---

## 10.13 Checklists

### 10.13.1 Checklist de coleta de midia

```text
[ ] Objetivo e PIRs escritos antes da coleta
[ ] Autorizacao/base legal registrada
[ ] Copia original preservada sem alteracao
[ ] Hash SHA256 gerado
[ ] Ambiente isolado utilizado
[ ] Metadados lidos com exiftool/ffprobe
[ ] Dados pessoais irrelevantes mascarados
[ ] Fonte e timestamp registrados
```

### 10.13.2 Checklist de verificacao

```text
[ ] Busca reversa realizada em fontes permitidas
[ ] Publicacao mais antiga procurada
[ ] Pistas visuais listadas como observacao, nao conclusao
[ ] Hipoteses alternativas registradas
[ ] Manipulacao avaliada com cautela
[ ] Proveniencia verificada quando disponivel
[ ] Confianca atribuida por achado
```

### 10.13.3 Checklist de privacidade

```text
[ ] Nenhuma tentativa de identificar pessoa privada
[ ] Rostos mascarados quando nao relevantes
[ ] Nenhum endereco residencial inferido
[ ] Nenhum dado de menor explorado
[ ] Nenhum dado sensivel mantido sem necessidade
[ ] Mascaramento aplicado no relatorio
```

### 10.13.4 Checklist de cadeia de custodia

```text
[ ] ID de evidencia atribuido
[ ] Quem coletou registrado
[ ] Quando coletou registrado (UTC)
[ ] Onde estava registrado
[ ] Como coletou registrado
[ ] Hash gerado
[ ] Transformacoes documentadas
[ ] Local de armazenamento registrado
[ ] Controle de acesso definido
```

---

## 10.14 Erros comuns

| Erro | Correcao |
|---|---|
| "GPS no EXIF, logo sei onde a pessoa mora" | GPS indica ponto de captura, nao residencia; nao inferir |
| "Busca reversa encontrou, logo e a mesma imagem" | Comparar contexto e versao |
| "ELA mostrou diferenca, logo e fake" | Tratar como indicio e buscar correlacao |
| "Sombra indica hora exata" | Estimar periodo amplo e registrar incerteza |
| "Placa legivel, logo local confirmado" | Cruzar com mapa e segunda fonte |
| "Video curto, nao precisa de hash" | Qualquer artefato deve ser hasheado |
| "Imagem publica, posso publicar rosto" | Avaliar necessidade, mascarar e documentar base legal |

---

## Exercicios

1. Explique a diferenca entre data de captura, data de upload e data de publicacao com um exemplo hipotetico.
2. Use exiftool em uma imagem sua (criada para o exercicio) e liste tres tags encontradas.
3. Crie uma copia sanitizada de uma imagem propria e compare os hashes antes e depois.
4. Descreva um fluxo de busca reversa para verificar uma foto de evento publico, sem identificar participantes.
5. Monte uma tabela com quatro pistas visuais e duas hipoteses alternativas para cada uma.
6. Explique por que sombras nao determinam hora exata e como registrar essa incerteza.
7. Classifique cinco achados de uma analise de manipulacao como fato, indicio ou hipotese.
8. Escreva um paragrafo explicando por que ausencia de Content Credentials nao prova falsificacao.
9. Crie um template de evidencia para um video publico com hash e transformacoes registradas.
10. Reformule o pedido "descubra onde essa pessoa esteve" em um PIR etico sobre cena publica.

### Criterios de avaliacao dos exercicios

- O objetivo e o escopo estao escritos?
- A analise evita identificar ou localizar pessoas privadas?
- Cada achado tem fonte, timestamp e confianca?
- O original foi preservado e o hash registrado?
- A conclusao separa fato, indicio e hipotese?
- A privacidade de terceiros foi protegida?

---

## Referencias

- Bellingcat, Open Source Verification Handbook and guides on image and video verification.
- exiftool documentation, official usage and tag reference.
- FFmpeg and ffprobe documentation, frame extraction and metadata inspection.
- C2PA specification and Content Credentials guidance.
- OpenStreetMap documentation and public map data licensing notes.
- NIST, guidance on digital evidence handling and integrity.
- FIRST, Traffic Light Protocol (TLP).
- LGPD — Lei 13.709/2018.
- GDPR — Regulation (EU) 2016/679.
- National guidelines on image rights and privacy in public spaces (consult local counsel).

As referencias completas e atualizadas por tema aparecem nos capitulos correspondentes.
