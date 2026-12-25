# Maquete 3D do Paraíba do Sul, do Guandu e do Cantareira: arquivos

Estes são os arquivos de uma maquete 3D interativa da bacia do rio Paraíba do Sul, do Guandu e do Sistema Cantareira. A página da maquete lê cada um conforme a pessoa navega.

A maquete é ilustrativa e não tem caráter oficial. Ela não serve para medir distância, altura, área ou volume. Parte das formas e das alturas é aproximada. Os números do dia, como vazão e volume, não estão aqui.

## O que há em cada arquivo

| Arquivo | Conteúdo |
|---|---|
| `versao.json` | data da versão e código de cada arquivo |
| `dados/maquete.json` | textos, medidas e fontes das fichas, túneis, cidades, passeios e créditos |
| `dados/manifesto.json` | lista dos pedaços de terreno e dos modelos de cada um |
| `dados/*.relevo`, `*.webp` e `*_agua.png` | relevo, imagem do terreno e água das áreas maiores |
| `dados/*.entorno` | relevo, imagem e água em volta das estruturas; os mais próximos trazem também árvores e casas |
| `dados/*.modelo` | modelos 3D das usinas, barragens, elevatórias e bocas de túnel |
| `dados/rios.json`, `setas.json` e `pontes.json` | rios, sentido da água e pontes |
| `dados/mascara_bacia.png` | contorno das bacias |

## Créditos e licenças

- **Relevo:** ANADEM (ANA e UFRGS).
- **Reservatórios e limite das bacias:** ANA, SNIRH.
- **Imagem do terreno:** ESA WorldCover 2021, com dados modificados do Copernicus Sentinel-2 (2021), processados pelo consórcio ESA WorldCover, e CBERS-4A WPM, do INPE. Os dois com licença CC BY 4.0. As imagens foram recortadas e tiveram as cores ajustadas.
- **Altura das árvores:** Meta e World Resources Institute, High Resolution Canopy Height Maps, 2024, licença CC BY 4.0, com imagens de origem © 2016 Maxar.
- **Casas:** Microsoft, Global ML Building Footprints, e © colaboradores do OpenStreetMap, licença ODbL.
- **Rios, rodovias, pontes, cidades e barragens:** © colaboradores do OpenStreetMap, licença ODbL.
- **Medidas das barragens:** dados abertos da ANEEL, Fiscalização da Segurança de Barragens, licença ODbL, e os documentos citados na ficha de cada estrutura.
- **Unidades geradoras e parte dos níveis dos reservatórios:** ONS, portal de dados abertos, licença Creative Commons Atribuição.

Nomes e logotipos nas fachadas são das empresas e aparecem só para retratar o lugar.

Os dados derivados do OpenStreetMap seguem a ODbL. Quem publicar dados feitos a partir deles precisa citar os colaboradores do OpenStreetMap e usar a mesma licença. O mesmo vale para o que vem das casas da Microsoft e da base da ANEEL, com o crédito de cada uma.

Textos das licenças: [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) e [direitos do OpenStreetMap](https://www.openstreetmap.org/copyright).
