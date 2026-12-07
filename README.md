# Tarifas de energia das distribuidoras brasileiras

Bases abertas, em CSV, com as tarifas de energia elétrica de todas as distribuidoras do Brasil, montadas a partir dos dados abertos da Aneel. Atualizadas automaticamente todo dia pelo [Watt Certo](https://wattcerto.com.br/).

## Arquivos

| Arquivo | O que tem |
|---|---|
| `tarifas_b1_residencial.csv` | Tarifa residencial B1 convencional vigente de cada distribuidora (TUSD, TE e total em R$/kWh sem imposto) |
| `tarifas_b1_historico.csv` | Histórico da tarifa residencial B1 por vigência |
| `tarifas_b1_tarifa_social.csv` | Tarifa Social e Desconto Social, por faixa |
| `tarifas_b1_branca.csv` | Tarifa branca residencial, por posto (ponta, intermediário, fora de ponta) |
| `tarifas_b1_fio_b.csv` | Componente TUSD Fio B da tarifa B1 residencial |
| `tarifas_b2_b3.csv` | Tarifas dos subgrupos B2 (rural) e B3 (comercial e demais) |
| `tarifas_grupo_a.csv` | Tarifas do Grupo A (alta e média tensão), por modalidade e posto |
| `reajustes.csv` | Mudanças de tarifa por distribuidora: antes, depois e resolução homologatória |
| `bandeiras.csv` | Bandeira tarifária do mês e adicional em R$/kWh |
| `qualidade_distribuidoras.csv` | DEC e FEC anuais por distribuidora e do Brasil, com o IASC do ano |
| `solar_municipios.csv` | Sistemas de geração distribuída por município e classe (sem dado de titular), com domicílios do Censo 2022 |

Cada linha traz a fonte e a data de leitura. O método de cada cálculo está em [Como calculamos](https://wattcerto.com.br/como-calculamos/).

## Licença e fonte

Contém dados da Aneel (Agência Nacional de Energia Elétrica), disponibilizados sob a licença [Open Data Commons Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), e processados pelo Watt Certo. Fonte: [Portal de Dados Abertos da Aneel](https://dadosabertos.aneel.gov.br).

Estas bases são derivadas e seguem sob a mesma licença ODbL 1.0: pode usar, inclusive para fins comerciais, citando a fonte e mantendo a mesma licença em bases derivadas. O texto completo da nota de licença está em `LICENCA.txt`.

Os domicílios de `solar_municipios.csv` vêm do Censo 2022 do IBGE (SIDRA, tabela 4712, variável 381), com crédito ao IBGE.

## Como citar

> Watt Certo, a partir de dados abertos da Aneel (ODbL 1.0). https://github.com/wattcerto/dados

## Atualização

Um workflow do GitHub Actions copia todo dia os arquivos publicados em `https://wattcerto.com.br/dados/` e grava aqui só quando algo muda. O histórico de commits mostra cada mudança de tarifa.
