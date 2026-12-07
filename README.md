# PMO de inaugurações

Painel para acompanhar as etapas de abertura de lojas e inaugurar na data. Usa uma planilha Excel como base de dados.

**Cada prédio é uma loja. Cada janela é uma etapa. Concluiu, a luz acende.**

### [Abrir o painel](https://dvblim.github.io/pmo-inauguracoes/)

![Visão geral: uma rua com as lojas, os prazos por semana e a pontualidade por área](imagens/visao.png)

> Todos os dados são fictícios.

## O que ele faz

- Conta os prazos para trás a partir da data de inauguração.
- Mostra o que atrasou, o que vence logo e qual ação foi combinada.
- Registra datas, anotações e decisões das reuniões e gera a ata.
- Compara o ritmo de 2027 com 2025 e 2026 e aponta o maior gargalo.
- Indica até quando uma data prevista é confiável, com um cone de incerteza.

## Ritmo e cone de incerteza

![Ritmo: inaugurações acumuladas, cone de incerteza, gargalos por processo e insights](imagens/ritmo.png)

O cone mede quanto as lojas de 2025 e 2026 se afastaram do plano e se abre até caberem 8 de cada 10. O limite é onde a margem passa de 15 dias.

## Reuniões

![Reuniões: grade de datas por loja e processo, anotações e decisões](imagens/reunioes.png)

## Loja

![Loja: etapas planejadas e realizadas de uma loja](imagens/loja.png)

## Como testar

1. Abra o painel no Chrome ou no Edge. Ele começa em modo de demonstração, sem gravar nada.
2. Para gravar, baixe `dados/pmo-inauguracoes.xlsx`, clique em **Abrir planilha** e escolha o arquivo.
3. Feche a planilha no Excel antes de gravar pelo painel. Os dados não saem do seu computador.

## Sobre este repositório

Aqui está a versão compactada do painel, pronta para uso. O código-fonte original não foi publicado. O painel foi construído com apoio de inteligência artificial.
