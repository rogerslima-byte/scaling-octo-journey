# Rotina: relatório quinzenal de métricas (dias 14 e 28, de manhã)

Período: os 14 dias que terminaram ontem. Comparação: os 14 dias anteriores. (O Windsor.ai de teste guarda só 30 dias, então o comparativo cabe no limite.)

1. Ler `config/account.md` (contas, brandId do Metricool, regras).
2. Instagram (Windsor, conector `instagram`): puxar `get_fields` primeiro, depois os últimos 14 dias com `date, media_type, media_caption, media_permalink, media_reach, media_views, media_saved, media_shares, media_engagement` e o total de `followers_count`, `follower_count_1d`, `reach_followers`, `reach_non_followers`.
3. TikTok: primeiro Windsor (conector `tiktok_organic`, se estiver conectado); senão Metricool (brandId 7904241), métricas `TKPO02, TKPO05, TKPO07, TKPO08, TKPO09, TKPO10, TKPO13` dos últimos 14 dias. Se nenhum devolver vídeos, escrever "TikTok sem dados: verificar sincronização".
3b. Vendas: ler `sales/leads.md` e calcular leads novos, conversas ativas, fechamentos e conversão por palavra-chave. Relacionar com o post de origem. Se o arquivo estiver vazio, escrever "sem leads registrados" e lembrar o usuário de preencher.
4. Facebook (Windsor, conector `facebook_organic`): alcance e engajamento das 3 páginas, se houver dados.
5. Escrever `reports/AAAA-MM-DD-quinzenal.md` com: números da quinzena, variação contra os 14 dias anteriores, top 3 posts, pior post, 3 recomendações para a próxima quinzena.
6. Regras: nunca inventar número; campo vazio vira "sem dado". Se uma rede falhar, dizer qual e por quê.
7. Commit em uma branch `relatorio-quinzenal-AAAA-MM-DD` e push. Não mexer em `approvals/`.
