# Painel da Propriedade Intelectual — NIT IFFar

Dashboard público de acompanhamento dos ativos de Propriedade Intelectual (PI) do NIT IFFar, alimentado dinamicamente pela API em Google Apps Script vinculada à planilha de controle.

## Funcionalidades
- Leitura em tempo real ao carregar/atualizar a página (`F5` / botão **Atualizar dados**) via Google Apps Script (`doGet`).
- Filtros dinâmicos por **Campus**, **Ano**, **Tipo de P.I** e **Situação**, alimentados pela aba `parametros` da planilha.
- Indicadores (KPIs), gráficos de evolução anual, tipos de proteção, ranking por campus, distribuição por situação e tabela paginada.
- Reutilizável para outros painéis com o mesmo layout via parâmetros de URL:
  - `?appsScriptUrl=URL_DO_WEB_APP&title=Titulo%20do%20Painel`
  - ou atalho `?api=URL_DO_WEB_APP&title=Titulo%20do%20Painel`
