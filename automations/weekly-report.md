# Rotina: relatório mensal de métricas e campanhas (dia 1, de manhã)

Período: o mês civil que terminou ontem. Comparação: o mês anterior, **se houver dado**. O Windsor.ai de teste guarda só 30 dias e o Metricool tem dados desde 05/11/2026, então no primeiro relatório (novembro) o comparativo vem dos relatórios já salvos em `reports/`; escrever "sem dado" onde não houver base. Os resultados devem ser lidos junto com as campanhas do mês (ex.: Black Friday) e os produtos da esteira de vendas.

1. Ler `config/account.md` (contas, brandId do Metricool, regras).
2. Instagram (Windsor, conector `instagram`): puxar `get_fields` primeiro, depois o mês com `date, media_type, media_caption, media_permalink, media_reach, media_views, media_saved, media_shares, media_engagement` e o total de `followers_count`, `follower_count_1d`, `reach_followers`, `reach_non_followers`.
3. TikTok: primeiro Windsor (conector `tiktok_organic`, se estiver conectado); senão Metricool (brandId 7904241), métricas `TKPO02, TKPO05, TKPO07, TKPO08, TKPO09, TKPO10, TKPO13` do mês. Se nenhum devolver vídeos, escrever "TikTok sem dados: verificar sincronização".
3b. Vendas: ler `sales/leads.md` e calcular leads novos, conversas ativas, fechamentos e conversão por palavra-chave. Relacionar com o post de origem. Se o arquivo estiver vazio, escrever "sem leads registrados" e lembrar o usuário de preencher.
4. Facebook (Windsor, conector `facebook_organic`): alcance e engajamento das 3 páginas, se houver dados.
5. Escrever `reports/AAAA-MM-mensal.md` com: números do mês, variação contra o mês anterior (ou "sem dado"), top 3 posts, pior post, **bloco de campanhas e produtos** (cada campanha ou produto do mês com seus posts, alcance, leads e fechamentos, lendo `sales/funil.md` e `sales/leads.md`; listar produtos novos na esteira e quais ainda não têm conteúdo ou palavra-chave) e 3 a 5 recomendações para o mês seguinte, ajustadas ao calendário de campanhas e aos produtos.
6. Regras: nunca inventar número; campo vazio vira "sem dado". Se uma rede falhar, dizer qual e por quê.
7. Commit em uma branch `relatorio-mensal-AAAA-MM` e push. Não mexer em `approvals/`.
