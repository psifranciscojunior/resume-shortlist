<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Shortlist de currículos

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

Triar muitos currículos e montar o material de apresentação para o gestor era manual e demorado, e cada processo saía num formato diferente.

## A solução

- O recrutador informa gestor, vaga e anúncio, e revisa os critérios da vaga, um por linha
- Lê currículos em PDF com texto selecionável, DOCX e TXT, e avisa quando um PDF escaneado precisa de OCR
- Faz uma conferência preliminar de aderência pela menção a cada critério
- Gera um Excel e um PDF único por processo, com o mesmo nome-base: capa, leitura da vaga, resumo executivo, perfil e perguntas de entrevista por candidato e um texto sugerido ao gestor
- Nada é enviado automaticamente: o recrutador revisa e decide

## Como funciona

```mermaid
flowchart LR
  A[Currículos PDF/DOCX/TXT] --> B[Extração de texto]
  C[Critérios da vaga] --> D[Aderência preliminar]
  B --> D
  D --> E[Excel da shortlist]
  D --> F[PDF de apresentação]
  E --> G{{Recrutador decide}}
  F --> G
```

## Resultados

- Material padronizado em todos os processos
- Menos tempo montando apresentações para o gestor
- A decisão continua com o recrutador, com os limites da análise explícitos

## Privacidade e LGPD

Roda localmente, no computador do recrutador. O histórico e os registros ficam na máquina, e nenhum currículo é enviado para fora. A ausência de informação no currículo é indicada, nunca presumida.

## Telas (dados fictícios)

<img src="docs/01-app.png" width="100%" alt="Tela do app: vaga, critérios e currículos">

<sub>Tela do app: vaga, critérios e currículos</sub>

<img src="docs/02-pdf.png" width="100%" alt="Página do PDF de apresentação de um candidato">

<sub>Página do PDF de apresentação de um candidato</sub>

## Stack

`Python` · `App desktop` · `Excel` · `PDF`
