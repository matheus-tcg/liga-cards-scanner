# Contexto: selados Pokémon PT-BR no eBay US (para o scanner de sealed products)

Resumo de uma pesquisa feita no eBay.com em 17/10/2026. Objetivo: entender como os produtos Pokémon selados em português (Brasil) estão listados nos EUA, quanto vendem e a que preço, para comparar com o que o scanner já faz com produtos em inglês na Liga Pokémon.

---

## 1. Como os produtos PT-BR aparecem no eBay US

- Ninguém usa o nome da coleção em português no título. Buscar "Megaevolução", "Evoluções Prismáticas", "Treinador Avançado", "Rivais Predestinados" retorna **0 resultados**.
- Padrão de título: `[nome da coleção em inglês] + [tipo do produto] + Sealed + marcador de idioma`. O marcador fica quase sempre no fim: `Portuguese`, `PORTUGUESE Brazil`, `Portuguese-BR`, `Brazilian`, `Brazilian Version`, `PT/BR 🇧🇷`, `[BR]`, `Portugese` (erro comum de grafia).
- O item specific "Language: Portuguese" existe em parte dos anúncios, mas não dá para confiar só nele — muitos anúncios só sinalizam no título.
- Query que funcionou (sintaxe eBay, parênteses = OR):

```
pokemon (portuguese,portugues,brazilian,brazil,pt-br,"pt br",portugese) ("booster box","booster bundle",etb,"elite trainer",booster,blister,sleeved,tin,"collection box","premium collection","box set",sealed,lacrado,display,packs)
```

- Filtros usados: `LH_Sold=1&LH_Complete=1` (vendidos, ~90 dias), `_ipg=240`, sem filtro de localização (os vendedores do Brasil aparecem como "international sellers" e são parte relevante do mercado).
- Ruído a excluir: decks/livros vintage da era EX (2004–2007: Legend Maker, Unseen Forces, Ruby & Sapphire, "half deck", "book", "livro ilustrado") e singles. Eles dominam a busca por "portuguese" se não forem filtrados.

### Mapeamento de coleções (EN ↔ PT-BR) usado nas buscas

| Código | Nome em inglês (usar na busca eBay) | Nome PT-BR (Liga / Copag) |
|---|---|---|
| SV8.5 | Prismatic Evolutions | Evoluções Prismáticas |
| SV9 | Journey Together | Amigos de Jornada |
| SV10 | Destined Rivals | Rivais Predestinados |
| ME01 | Mega Evolution | Megaevolução |
| ME02 | Phantasmal Flames | Chamas Fantasmagóricas (confirmar na Liga) |
| ME03 | Perfect Order | confirmar na Liga |
| ME04 | Chaos Rising | confirmar na Liga |
| — | Pitch Black | confirmar na Liga |
| — | Ascended Heroes | confirmar na Liga |
| ME06 | Delta Reign (pré-venda, lança 06/11/2026) | confirmar na Liga |

Nomes de produto: Booster Box = "Booster Box" (Liga às vezes "Box 36 boosters"); ETB = "Elite Trainer Box" / "Box Treinador Avançado"; Booster Bundle = "Booster Bundle" (6 boosters); Blister 3/4 pack = "Triple Pack" / "Quad Pack" / "Blister Triplo/Quádruplo"; Sleeved Booster = "Booster Sleeved" / "Booster Lacrado".

---

## 2. Volume de vendas (busca "sold", 20/07 → 17/10/2026)

154 anúncios vendidos com termo português/brasileiro, US$ 24,7k no total. Separando por tipo:

| Categoria | Vendas | Faturamento USD | Ticket médio | Vendedor nos EUA / no Brasil |
|---|---|---|---|---|
| Decks/livros vintage era EX e WOTC | 50 | 7.849 | 157 | 28 / 1 |
| Booster Box | 19 | 6.429 | 338* | 10 / 9 |
| Box / Collection / Tin | 19 | 2.660 | 140 | 6 / 13 |
| Booster pack avulso | 12 | 2.421 | 202* | 8 / 3 |
| Lote de boosters / Bundle | 14 | 2.007 | 143 | 7 / 7 |
| Blister 3/4 pack | 26 | 1.769 | 68 | 18 / 8 |
| Promo selado (staff/prerelease) | 3 | 420 | 140 | 2 / 0 |
| **ETB** | **0** | — | — | — |

*Ticket inflado por vintage: Booster Box Diamond & Pearl 2007 PT vendeu por US$ 2.440 e US$ 906; booster pack Base Set 1999 PT por US$ 1.500.

Só selado moderno (sem vintage): **93 vendas ≈ US$ 15,7k em 90 dias (~US$ 5k/mês)**, 55% de vendedores localizados nos EUA, 43% no Brasil.

### Por que o número real é maior

A busca "sold" do eBay mostra cada anúncio uma vez, mesmo que ele tenha estoque múltiplo. O contador "X sold" dos anúncios ativos revela o acumulado:

| Anúncio ativo | Preço | Vendidos (acumulado) | Link |
|---|---|---|---|
| braziliancollectibles27 — Booster Box Phantasmal Flames PT | $175 | 65 | https://www.ebay.com/itm/227069238639 |
| braziliancollectibles27 — Booster Box Mega Evolution PT | $159 | 49 | https://www.ebay.com/itm/227018162099 |
| railou_brazil — Box Set Mega Charizard X ex Oricorio (BR) | $142 | 23 | https://www.ebay.com/itm/127635007117 |
| andre17 — Box Set Mega Charizard X ex Oricorio (BR) | $149 | 19 | https://www.ebay.com/itm/188546194647 |
| braziliancollectibles27 — Prismatic Evolutions mini booster (lote) | $99 | 15 | https://www.ebay.com/itm/227300975696 |
| braziliancollectibles27 — Ascended Heroes quad pack blister | $49 | 14 | https://www.ebay.com/itm/227251824641 |
| desiredgadgets — Premium Box Umbreon & Espeon (BR) | $139 | 12 | https://www.ebay.com/itm/306722083261 |
| desiredgadgets — Box Set Mega Charizard X (BR) | $142 | 10 | https://www.ebay.com/itm/306722080399 |

Dois anúncios de um único vendedor somam 114 booster boxes (~US$ 19k) — mais que toda a busca "sold" mostra. Estimativa conservadora: 15–25 booster boxes PT-BR/mês vendidas no eBay US somando todos os vendedores.

---

## 3. Benchmarks de preço (vendidos, USD, sem frete)

| Produto PT-BR | Faixa vendida | Observação |
|---|---|---|
| Booster Box Mega Evolution | 124 (leilão EUA) – 159 (BIN Brasil) | |
| Booster Box Phantasmal Flames | 150 (BIN EUA) – 175 (BIN Brasil); outlier 250 | mais vendido da categoria |
| Booster Box Pitch Black | 145 | |
| Booster Box Chaos Rising | 139 (ativo) | |
| Booster Box Destined Rivals | 119 – 262 | |
| Booster Box Twilight Masquerade | 75 (leilão) | |
| Booster Bundle Prismatic Evolutions (6 packs) | 80 (EUA) | único bundle "de verdade" vendido |
| Lote 18 boosters (Prismatic / Ascended Heroes) | 125 – 130 (EUA) | anunciado como "booster bundle 18 packs" — na prática é lote de 3 bundles ou 18 sleeved |
| Blister 3 pack | 30 – 35 (EUA, leoepf) / 18 – 31 (Brasil) | vende toda semana |
| Blister 4 pack | 35 (EUA) / 20 – 28 (Brasil) | |
| 4x sleeved booster | 30 (EUA) | |
| Booster avulso moderno | 10 – 30 | |
| Box Set Mega Charizard X ex (Copag) | 104 – 149 | |
| Premium Box Umbreon & Espeon | 129 – 140 | |
| Premium Collection Prismatic | 160 | |
| ETB Pitch Black | 95 + 35 frete (ativo, 0 vendas) | único ETB PT-BR listado |

Frete: vendedores do Brasil cobram US$ 22–35 e o comprador paga "import fees"; vendedores nos EUA costumam dar frete grátis — esse é o diferencial de quem já tem estoque lá.

Vendedores recorrentes de PT-BR moderno: braziliancollectibles27 (Brasil, 1,5k feedback, loja https://www.ebay.com/usr/braziliancollectibles27), percival22forever (Brasil), andre17 (Brasil, 9k), railou_brazil, desiredgadgets, brazil_ecomm (Brasil); leoepf (EUA, blisters/box sets), alicecollectiblesus (EUA, booster box e lotes), thedistortionzone (EUA), ryans_cardhouse (EUA, leilões), probstein123 (EUA, leilões).

---

## 4. Links úteis

- ETB Pitch Black PT (único): https://www.ebay.com/itm/257634909874
- Bundle Mega Evolution PT-BR 18 boosters: https://www.ebay.com/itm/365948113011
- Bundle Prismatic PT-BR 18 boosters: https://www.ebay.com/itm/365948134192
- Lote Prismatic 18 packs (EUA): https://www.ebay.com/itm/398352027882
- Bundle Prismatic PT vendido 12/08 por $79,88: https://www.ebay.com/itm/318568600748
- Planilha com os 154 vendidos e link de cada anúncio: `ebay_vendidos_pokemon_ptbr_90d.csv` (colunas: data, preço, lances, local, vendedor, categoria, título, link)

---

## 5. Cuidados ao comparar PT-BR vs EN

1. Comparar produto com produto (mesma coleção, mesmo formato, mesma quantidade de packs). "Booster bundle 18 packs" não é o mesmo SKU que "booster bundle 6 packs".
2. Separar preço de vendedor nos EUA (frete grátis) de vendedor no Brasil (frete + import fees) — o preço líquido para o comprador é diferente.
3. Leilão ≠ BIN. Leilões (ryans_cardhouse, probstein) fecham 20–30% abaixo do BIN.
4. Excluir vintage (era EX, WOTC, Diamond & Pearl) por palavras-chave negativas: `-"half deck" -book -livro -2004 -2005 -2006 -2007 -"legend maker" -"unseen forces" -"ruby & sapphire"`.
5. ETB PT-BR: zero histórico de venda. Não dá para inferir preço — testar com 2–3 unidades.
6. Volume PT-BR é uma fração do EN. Usar o contador "X sold" dos anúncios ativos como sinal de demanda, não só a busca "sold".

---

## 6. PROMPT para colar na sessão do scanner

```
Contexto: anexo acima um resumo de pesquisa feita no eBay US sobre produtos Pokémon selados em português (PT-BR). O scanner atual compara sealed products em inglês da Liga Pokémon com referências de preço nos EUA. Quero estender o scanner para também cobrir produtos em português e comparar os dois idiomas.

O que eu quero que você faça, de forma aditiva (sem quebrar o fluxo atual de produtos em inglês):

1. Catálogo de SKUs
   - Adicionar o campo `idioma` (EN | PT-BR) a cada SKU.
   - Para cada SKU EN já cadastrado, criar o equivalente PT-BR quando existir (mesma coleção, mesmo formato, mesma quantidade de packs). Usar a tabela de mapeamento de coleções do contexto; onde estiver "confirmar na Liga", buscar o nome oficial na própria Liga Pokémon antes de cadastrar.
   - Guardar em cada SKU PT-BR: nome da coleção em inglês (para busca no eBay), nome em português (para busca na Liga), código do set (SV8.5, ME01…), tipo (booster box, ETB, booster bundle, blister 3/4 pack, sleeved booster, box set/premium collection) e quantidade de packs.

2. Coleta na Liga Pokémon
   - Reusar a rotina atual de scraping, apontando para os produtos em português (título da Liga em PT-BR).
   - Registrar: menor preço, mediana, quantidade de vendedores/anúncios, estoque somado, data da coleta. Preço em BRL.

3. Coleta no eBay US para PT-BR
   - Montar a query com nome da coleção em inglês + tipo de produto + grupo OR de marcadores de idioma: (portuguese,portugues,brazilian,brazil,pt-br,"pt br",portugese).
   - Nunca usar o nome da coleção em português na busca do eBay (retorna zero).
   - Excluir vintage com palavras-chave negativas: -"half deck" -book -livro -"legend maker" -"unseen forces" -"ruby & sapphire" -2004 -2005 -2006 -2007 -1999.
   - Coletar separadamente: (a) vendidos (LH_Sold=1&LH_Complete=1), (b) ativos BIN (LH_BIN=1). Para cada anúncio: preço, frete, localização do item (US / BR / outro), vendedor, formato (leilão/BIN), contador "X sold" quando existir, link.
   - Validar o match do SKU pelo título: confirmar coleção, tipo e quantidade de packs (um anúncio "18 packs booster bundle" não é o SKU "booster bundle 6 packs"). Guardar o anúncio como "match incerto" quando a quantidade não estiver clara.
   - Deduplicar por item id. Somar o "X sold" dos anúncios ativos como indicador de demanda acumulada.

4. Comparação
   - Para cada par de SKUs (EN, PT-BR) gerar uma linha com: preço Liga EN (BRL), preço Liga PT-BR (BRL), eBay sold mediana EN (USD), eBay sold mediana PT-BR (USD), eBay menor BIN EN e PT-BR com vendedor nos EUA (USD), nº de vendas 90d EN e PT-BR, soma do "X sold" ativo PT-BR.
   - Calcular: spread PT-BR vs EN no eBay (%), e margem bruta estimada de comprar PT-BR na Liga e vender no eBay US, com os parâmetros configuráveis: câmbio USD/BRL, taxa eBay (padrão 13,6%), frete estimado por tipo de produto, e opcionalmente comissão da Probstein (85–95% escalonado) para o cenário de consignação.
   - Separar os benchmarks de preço por localização do vendedor (EUA x Brasil) e por formato (leilão x BIN) — não misturar numa única mediana.

5. Saída
   - Mesma tabela/relatório que o scanner já gera, com as colunas novas, filtrável por idioma.
   - Flag de "sem histórico" quando um SKU PT-BR não tiver nenhuma venda nos 90 dias (caso do ETB), em vez de mostrar preço zero.
   - Primeira rodada: rodar apenas para Mega Evolution, Phantasmal Flames, Prismatic Evolutions, Destined Rivals e Journey Together, nos formatos booster box, booster bundle, blister 3/4 pack e sleeved booster. ETB entra como teste.

Antes de implementar, me mostre: a lista de SKUs PT-BR que você vai cadastrar (com o nome da Liga e o nome em inglês para o eBay), e a query exata que vai usar no eBay para cada um. Só depois de eu aprovar, implemente.
```
