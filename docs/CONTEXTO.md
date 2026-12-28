# Contexto do painel

O [HTML autônomo](../index.html) concentra os dados públicos. Edite `metrics` para os indicadores reportados e `benchmarks` para as latências. A decisão de uso e a cronologia ficam nas respectivas seções do HTML. A coleção `DATA` alimenta a visão filtrável de outubro.

Preserve a cronologia ao receber novas medições. As suítes têm escopos distintos. Um resultado de teste isolado não encerra automaticamente bugs de integração.

Consulte o [estado atual](contexto-compartilhado/ESTADO-ATUAL.md), o [histórico de mudanças](../CHANGELOG.md) e as [pendências](../BACKLOG.md).

A coleção `missions` alimenta a linha do tempo e os marcos de dezembro das Missões 03 a 07. Os resultados exibidos nos cards representam rodadas específicas, sem acumular reexecuções. O resultado de 60/60 se refere ao roteiro original do painel, já incluído nas 90 asserções da rodada completa. Consulte os [achados DASH-001 a DASH-007 e GOV-001](relatorios-tecnicos/MISSAO-06.md#achados) antes de alterar a identificação dos períodos.

## Missão 07

A base histórica permanece em `DATA`. O objeto `revisions` registra as três revisões de dezembro e gera `current`. Os indicadores globais usam a matriz integral. A pesquisa da matriz usa o estado de dezembro. Os filtros do snapshot continuam recalculando somente a visão histórica. A coleção `operational` registra a segunda rodada separadamente.

A Missão 06 foi publicada no GitHub Pages. A Missão 07-C foi homologada em 28/12/2026 e publicada após o PR #3 (merge `32861f3`). O hotfix 07-D regulariza os textos de status. Ver [fontes e critérios](relatorios-tecnicos/MISSAO-07.md).
