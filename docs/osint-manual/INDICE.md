---
layout: default
title: "INDICE"
---

# Manual de OSINT: do zero ao avancado — Indice

---

| # | Capitulo | Tema Principal |
|---|----------|----------------|
| 00 | [Prefacio](00-prefacio.md) | Escopo, etica, laboratorio, como usar o manual |
| 01 | [Fundamentos de OSINT](01-fundamentos-osint.md) | Conceitos, ciclo de inteligencia, tipos de fontes, limites legais |
| 02 | [Metodologia e Planejamento](02-metodologia-planejamento.md) | Requisitos, PIRs, plano de coleta, pivoting, documentacao |
| 03 | [OPSEC do Investigador](03-opsec-investigador.md) | Threat model pessoal, isolamento, anonimato etico, higiene operacional |
| 04 | [Laboratorio e Ferramentas Base](04-laboratorio-ferramentas-base.md) | VMs, navegadores, logging, gestao de evidencias, automacao segura |
| 05 | [Busca Avancada e Google Dorking](05-busca-avancada-google-dorking.md) | Operadores, dorks, descoberta responsavel, reducao de ruido |
| 06 | [Dominios, DNS e Infraestrutura](06-dominios-dns-infraestrutura.md) | WHOIS/RDAP, DNS, CT logs, ASN/IP, superficie de rede |
| 07 | [Superficie Web e Arquivos Publicos](07-superficie-web-arquivos.md) | Footprinting web, archives, tecnologias, exposicao acidental |
| 08 | [SOCMINT e Redes Sociais](08-socmint-redes-sociais.md) | Coleta publica, verificacao, vies, limites anti-doxxing |
| 09 | [Identidade, Email e Usernames](09-identidade-email-usernames.md) | Correlacao de handles, exposicao de contas, tratamento responsavel |
| 10 | [Imagens, Video e Geolocalizacao](10-imagens-video-geolocalizacao.md) | Metadados, busca reversa, GEOINT/chronolocation, verificacao |
| 11 | [Documentos, Metadados e Vazamentos](11-documentos-metadados-leaks.md) | PDF/Office metadata, indexacao publica, resposta a exposicao |
| 12 | [OSINT para Codigo e Supply Chain](12-osint-codigo-supply-chain.md) | Repositorios, secrets leaks, pacotes, SBOM, risco de cadeia |
| 13 | [Fontes Profundas e Dark Web](13-fontes-profundas-dark-web.md) | Conceitos, riscos, limites legais, monitoramento defensivo |
| 14 | [Automacao e Pipelines de OSINT](14-automacao-pipelines-osint.md) | Scripts, orquestracao, rate limits, reprodutibilidade, observabilidade |
| 15 | [Analise, Correlacao e Visualizacao](15-analise-correlacao-visualizacao.md) | Normalizacao, grafos, timelines, confidence scoring, falsos positivos |
| 16 | [Relatorios, Evidencias e Compliance](16-relatorios-evidencias-compliance.md) | Cadeia de custodia, reporting, LGPD/GDPR, compartilhamento |
| 17 | [Casos Reais, Defesa e Tendencias](17-casos-reais-defesa-tendencias.md) | Casos publicos, contramedidas anti-OSINT, programa defensivo, futuro |

---

## Dependencias

```
00 -> 01 -> 02 -> 03 -> 04
                 |
     +-----------+-----------+-----------+
     |           |           |           |
     05          06          07          08
     |           |           |           |
     +-----+-----+-----+-----+-----+-----+
           |           |           |
           09          10          11
           |           |           |
           +-----------+-----------+
                       |
                      12
                       |
                      13
                       |
                      14
                       |
                      15
                       |
                      16
                       |
                      17
```

## Caminhos de Leitura

### Iniciante
```
00 -> 01 -> 02 -> 05 -> 06 -> 08 -> 10 -> 16
```

### Investigador/Analista
```
00 -> 01 -> 02 -> 03 -> 04 -> 05 -> 06 -> 07 -> 08 -> 09 -> 10 -> 11 -> 15 -> 16 -> 17
```

### Seguranca/Blue Team
```
00 -> 01 -> 02 -> 04 -> 06 -> 07 -> 11 -> 12 -> 14 -> 16 -> 17
```

### Jornalismo/Verificacao
```
00 -> 01 -> 02 -> 05 -> 08 -> 10 -> 11 -> 15 -> 16
```
