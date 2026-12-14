# cerrado-sdm-barbatimao
Modelagem de nicho ecológico do barbatimão (Stryphnodendron adstringens) no Cerrado
1394 registros do GBIF para Stryphnodendron adstringens no Brasil, com coordenadas;
nomes de estados padronizados;
anos de 2012 a 2026;
estados líderes: SP, DF e MG, o que sugere viés de amostragem.
# Modelagem de nicho ecológico do barbatimão no Cerrado

Objetivo: Treinamento e portfólio 

## Status
🚧 Em andamento

## Dados
- Fonte: GBIF (Global Biodiversity Information Facility)
- Espécie: *Stryphnodendron adstringens* (barbatimão)
- Filtros: apenas Brasil, com coordenadas, sem problemas geoespaciais

## O que já foi feito
1. Download dos registros de ocorrência via API (`pygbif`): 1316 registros
2. Padronização dos nomes de estados (ex: `mg` → `minas gerais`)
3. Remoção de coordenadas duplicadas: 1316 → 897 registros
4. Primeiro mapa de pontos com `geopandas`

## Resultados até agora
- 73% dos registros vêm de espécimes de herbário (655 de 897)
- Estados com mais registros: MG, DF e SP
- Goiás, Mato Grosso e Tocantins estão no coração do Cerrado, mas têm poucos registros. O que isso diz sobre onde há dados versus onde a planta realmente ocorre?

## Próximos passos
- Filtrar pontos dentro do bioma Cerrado (limite do IBGE)
- Baixar variáveis climáticas (WorldClim)
- Treinar e validar o modelo de distribuição

## Como reproduzir
Abra o notebook `01_baixar_dados_gbif.ipynb` no Google Colab e execute todas as células.

## Créditos
Dados: GBIF.org
