Além dos status Popularidade, Ficha Limpa e Influência, cada político tem Status de Debate:

**Autoridade** (força)
**Apoio da Mídia** (defesa)
**Confiança** (velocidade)
**Retórica ** (precisão)

A divisão inicial de status de debates é feita a partir do **tipo de cada político**

**CONSERVADOR DE ESQUERDA:**

* AUTORIDADE: 200
* APOIO DA MÍDIA: 10
* RETÓRICA: 15
* CONFIANÇA: 15

**CONSERVADOR DE DIREITA:**

* AUTORIDADE: 200
* APOIO DA MÍDIA: 10
* RETÓRICA: 10
* CONFIANÇA: 20

**LIBERAL DE ESQUERDA:**

* AUTORIDADE: 150
* APOIO DA MÍDIA: 20
* RETÓRICA: 20
* CONFIANÇA: 15

**LIBERAL DE DIREITA:**

* AUTORIDADE: 150
* APOIO DA MÍDIA: 20
* RETÓRICA: 10
* CONFIANÇA: 20

## PASSAR DE LEVELS

Com o passar de levels, os status vão aumentando a partir da seguinte fórmula:

statusDeBatalha = x + (2 * level) --> para Apoio da Midia, Confiança e Retórica
statusDeBatalha = x + (10 * level) --> para Autoridade


---------------- // --------------------------------

O único status que é um int, é a Confiança; todos os outros são guardados em FLOAT