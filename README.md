# Dashboard Geoquímico — Taió

**Versão 1.0** · Projeto *Taió Plumbing System* (Mestrado em Geologia, UFSC)

🔗 **Acesso:** <https://thubaraleii.github.io/TAIO-DASH/dashboard_geoquimico.html>

Painel interativo de página única (Plotly + Leaflet) com os dados geoquímicos e de campo do sistema intrusivo de Taió,
organizado em três colunas: lista de dados, gráficos e mapa.

## Funcionalidades

**Coluna esquerda**
- Lista unificada de pontos de campo e amostras de geoquímica, com busca por nome ou litologia e seleção que sincroniza gráficos e mapa.
- Resumo dos corpos intrusivos (soleira e dique): área, volume estimado, número de polígonos e classificação Alto/Baixo-Ti.
- Apanhado estatístico de óxidos e elementos-traço (mínimo, máximo, média, mediana, médias por grupo Ti).

**Coluna central**
- **Coluna estratigráfica estimada (furo virtual)** para o ponto selecionado, a partir do modelo estratigráfico da seção 2D.
- **Diagramas gerais:** TAS, AFM e índice de Shand (A/NK × A/CNK).
- **Critérios de Peate et al. (1992):** 12 gráficos (SiO₂, TiO₂, P₂O₅, Fe₂O₃(t), Sr, Ba, Zr, Ti/Zr, Ti/Y, Zr/Y, Sr/Y, Ba/Y), dois por linha, com as janelas dos seis magma-tipos (Urubici, Pitanga, Paranapanema, Ribeira, Esmeralda, Gramado) sobrepostas às amostras.
- **Matrizes de conformidade** com os seis critérios, por grupo (Alto-Ti e Baixo-Ti): pontuação 0–12 por amostra e magma-tipo.
- **Padrões de ETR** normalizados ao manto primitivo (McDonough & Sun, 1995), apenas para amostras com os 14 elementos.
- **Discriminação tectônica Ti/V** (Shervais, 1982) e **diagramas de Harker** (SiO₂ × óxidos maiores).
- Distribuição por litologia e classificação de Ti.

**Coluna direita**
- Mapa Leaflet (Escuro, Rico, Satélite, Relevo, OSM) com camadas de campo, geoquímica e mapa geológico; clique nos pontos sincroniza com a lista e os gráficos.

**Geral:** tema claro/escuro; cor laranja para Alto-Ti e azul para Baixo-Ti em todos os painéis.

## Dados e métodos

- Geoquímica: 41 amostras (rocha total) de afloramentos e furos, com óxidos maiores e elementos-traço; campos derivados calculados na geração:
  Fe₂O₃(t) = FeO(t) × 1,1113; Ti = TiO₂ × 5990; razões Ti/Zr, Ti/Y, Zr/Y, Sr/Y e Ba/Y.
- Origem das amostras: 23 de afloramento (17 delas publicadas em Müller, 2018), 15 do furo da soleira Bela Vista (FRX) e 3 de referência.
- Critérios e janelas de Peate et al. (1992) aplicados sem alteração; as amostras não são reclassificadas — o grupo Alto/Baixo-Ti vem da planilha.
- Pontuação de conformidade: 1 ponto por critério (de 12) dentro da janela do magma-tipo.

## Idioma e navegação

- **Idioma:** o botão **EN / PT**, ao lado do logotipo, alterna a interface entre português e inglês em tempo real (menus, legendas, dicas, popups, rótulos e textos 3D). O padrão é **sempre o português**; o inglês vale na página aberta com `?lang=en`, parâmetro que o botão e os links entre as páginas repassam.
- **Hub:** o botão **← Hub** volta à página inicial do projeto, mantendo o idioma.
- **Tradução:** feita no navegador por dicionário (`tps_i18n_dict.py`, embutido na página por `tps_i18n.py` ao gerar o HTML). Dados de origem em português (por exemplo, descrições de campo e nomes próprios de unidades) permanecem no idioma original.

## Uso

Abra `dashboard_geoquimico.html` no navegador (o mapa usa tiles online) ou acesse a versão publicada.

## Regenerar os produtos

O repositório contém o HTML publicado e o script gerador. Para regenerar é necessário o conjunto de dados do projeto
(modelo digital de elevação, litologia, pontos de campo, lineamentos, poços), que **não é distribuído** neste repositório.

```bash
python gerar_dashboard_geoquimico.py
```

Dependências Python: `geopandas`, `numpy`, `pandas`, `plotly`, `pyproj`, `scipy`, `shapely`, `openpyxl`.

## Estrutura

```
dashboard_geoquimico.html        produto gerado
gerar_dashboard_geoquimico.py    gerador
assets/                          logotipo e ícones
```

## Referências

1. Müller, C. (2018). *Caracterização petrográfica e geoquímica de rochas intrusivas do Grupo Serra Geral no município de Taió, Santa Catarina, Brasil*. Trabalho de Conclusão de Curso (Geologia), Universidade Federal de Santa Catarina, Florianópolis. Orientador: B. L. Waichel; coorientador: L. Del Mouro.
2. Peate, D. W.; Hawkesworth, C. J.; Mantovani, M. S. M. (1992). Chemical stratigraphy of the Paraná lavas (South America): classification of magma types and their spatial distribution. *Bulletin of Volcanology*, 55, 119–139.
3. Bellieni, G.; Comin-Chiaramonti, P.; Marques, L. S.; Melfi, A. J.; Piccirillo, E. M.; Nardy, A. J. R.; Roisenberg, A. (1984). High- and low-TiO₂ flood basalts from the Paraná plateau (Brazil): petrology and geochemical aspects bearing on their mantle origin. *Neues Jahrbuch für Mineralogie, Abhandlungen*, 150, 273–306.
4. Le Bas, M. J.; Le Maitre, R. W.; Streckeisen, A.; Zanettin, B. (1986). A chemical classification of volcanic rocks based on the total alkali–silica diagram. *Journal of Petrology*, 27, 745–750.
5. Irvine, T. N.; Baragar, W. R. A. (1971). A guide to the chemical classification of the common volcanic rocks. *Canadian Journal of Earth Sciences*, 8, 523–548.
6. Shand, S. J. (1943). *Eruptive Rocks: Their Genesis, Composition, Classification, and Their Relation to Ore-Deposits*. 2nd ed. New York: John Wiley & Sons.
7. Maniar, P. D.; Piccoli, P. M. (1989). Tectonic discrimination of granitoids. *Geological Society of America Bulletin*, 101, 635–643.
8. McDonough, W. F.; Sun, S.-s. (1995). The composition of the Earth. *Chemical Geology*, 120, 223–253.
9. Shervais, J. W. (1982). Ti–V plots and the petrogenesis of modern and ophiolitic lavas. *Earth and Planetary Science Letters*, 59, 101–118.
10. Harker, A. (1909). *The Natural History of Igneous Rocks*. London: Methuen.
11. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
12. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
13. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
14. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
15. Agafonkin, V. **Leaflet** — an open-source JavaScript library for interactive maps. <https://leafletjs.com>
16. Plotly Technologies Inc. (2015). **Collaborative data science** (Plotly.js). Montréal. <https://plot.ly>
17. OpenStreetMap contributors. **OpenStreetMap**. <https://www.openstreetmap.org/copyright>
18. CPRM/SGB — Serviço Geológico do Brasil. **Geologia e Recursos Minerais do Estado de Santa Catarina — Mapa Geológico 1:500.000 (SIG SC)**. <https://geosgb.sgb.gov.br>
19. Harris, C. R. et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.
20. Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272.
21. Jordahl, K. et al. **GeoPandas**. Zenodo. <https://geopandas.org>; Gillies, S. et al. **Shapely** e **Rasterio**. <https://github.com/shapely/shapely>, <https://github.com/rasterio/rasterio>.

## Licença e uso

- **Código** (scripts de geração e JavaScript das páginas): licença **MIT** — ver [`LICENSE`](LICENSE).
- **Produtos gerados** (HTML, figuras, tabelas derivadas): **CC BY 4.0** — uso, adaptação e redistribuição permitidos com atribuição ao autor.
- **Dados de terceiros** incorporados mantêm as licenças e os termos das fontes originais (tabela em *Créditos e fontes de dados*).
- Os modelos são **interpretativos** e dependem da qualidade e da densidade dos dados de entrada; **não substituem** estudo geológico, hidrogeológico ou geotécnico de detalhe, nem devem ser usados como base única para decisões de engenharia, perfuração ou licenciamento.
- Fornecido “como está”, sem garantias de qualquer tipo.

Bibliotecas e ferramentas de terceiros, com suas licenças: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Créditos e fontes de dados

| Fonte | Uso | Termos |
|---|---|---|
| Levantamento de campo do autor | Pontos, estruturas, lineamentos e MDE de drone | CC BY 4.0 (autor) |
| Geoquímica de rocha total — LABLAM/UFSC, com participação do autor e de Caroline Müller | Amostras e classificação Alto/Baixo-Ti; 17 amostras publicadas em Müller (2018), analisadas no Acme Analytical Laboratories (Vancouver) | Citar Müller (2018) junto com este projeto |
| CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000 (SIG SC) | Geologia, falhas, fraturas e diques | Dados abertos CPRM/SGB — citar a fonte |
| Esri World Imagery | Imagem de satélite | Termos da Esri. Tiles © Esri — Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community |
| CARTO | Mapas base | © OpenStreetMap contributors © CARTO |
| OpenTopoMap | Mapa base de relevo | © OpenStreetMap contributors, SRTM; estilo © OpenTopoMap (CC-BY-SA) |
| OpenStreetMap (mapa padrão) | Mapa base | © OpenStreetMap contributors |

## Agradecimentos

A **Caroline Müller**, pelos dados de laboratório do LABLAM/UFSC, produzidos com a participação dela e do autor. Segundo Müller (2018), as saídas de campo, as análises químicas e as lâminas daquele trabalho tiveram apoio financeiro da Repsol.

## Como citar

> JESUS, A. H. de. **Dashboard Geoquímico — Taió**, versão 1.0. 2026. Projeto *Taió Plumbing System* — Mestrado em Geologia, UFSC. Disponível em: <https://thubaraleii.github.io/TAIO-DASH/dashboard_geoquimico.html>.

## Autoria

**Afonso Henrique de Jesus** — Mestrado em Geologia, Universidade Federal de Santa Catarina (UFSC).
Projeto: *Architecture and Geochemical Evolution of the Taió Intrusive Plumbing System* (Taió, SC — Bacia do Paraná).
