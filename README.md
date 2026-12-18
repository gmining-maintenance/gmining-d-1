# D-1 Intelligence — versão 0.4

Mesa de trabalho para reunião diária de manutenção. Aplicação estática, sem backend, com Tabler UI e uma seleção de Tabler Icons hospedados localmente.

## Uso

1. Importe **Ocorrências CSV** do BI de disponibilidade (MS4M), e **IW38 XLSX** do SAP. O CSV da IW38 também é aceito.
2. Selecione a data inicial. A janela tem 24 horas, de 17h30 até 17h30 do dia seguinte. Ocorrências que começaram antes e interceptam a janela aparecem no primeiro grupo.
3. A importação das duas bases associa automaticamente as ordens por TAG, intervalo de datas e similaridade técnica. Use **Auditar** para aceitar os vínculos da ocorrência atual, **Auditar lote** para revisar várias de uma vez (com seleção por alta confiança) ou **Vincular OS** para corrigir e salvar. **Autoassociar** recalcula os vínculos não auditados e adiciona novas ordens plausíveis. Associações auditadas e rejeições são preservadas.
4. Use **Tratativa** para registrar o estado real da parada, falha identificada, ação, eventual OS principal e rascunho de relatório por ordem. O SAP continua sendo a fonte oficial: criar notas e ordens, lançar relatórios e alterar status é feito no SAP. Reimporte a IW38 após atualizações.
5. O de-para padrão incorporado ao código é aplicado automaticamente. Use **De-para** apenas para ajustar exceções ou ativos sem equivalência. As associações de OS continuam sujeitas à validação de escopo.
6. Use **OS sem vínculo** para revisar as ordens importadas sem associação; nem toda ordem exige parada de máquina.
7. Antes de fechar/recarregar a aba, salve a sessão JSON. Ela preserva vínculos, auditorias, rejeições, mapa de TAGs, estado de parada e relatórios locais (não as bases importadas). Em outra reunião, restaure a sessão e importe as bases atuais. O CSV de tratativas pode ser exportado para registro da reunião.

## Interface 0.4

A barra superior concentra arquivos, sessão, tema claro/escuro, densidade confortável/compacta e modo apresentação (tipografia maior e tela cheia quando permitida). Os contadores do farol filtram a janela; o indicador de progresso mede ocorrências auditadas, separadamente do status SAP. O layout mantém a linha do tempo e as duas colunas com alturas sincronizadas. Tabler UI 1.4.0 (CSS) e Tabler Icons 3.34.1 (subconjunto SVG) são distribuídos com o aplicativo, sob MIT. Nenhuma requisição a CDN é necessária durante a reunião.

## Associação automática

As associações são provisórias até auditoria. Alta confiança exige proximidade de data e correspondência técnica mais específica; média indica evidência parcial ou data adjacente; baixa indica coincidência de TAG/data, escopo genérico, possível complementar ou competição entre ocorrências. Ordens antigas só entram em paradas curtas se houver compatibilidade técnica e proximidade/programação. Ordens criadas durante paradas longas podem ser complementares. Quando a descrição e a data não sustentam vínculo, a ocorrência permanece vermelha. A mesma OS pode ser associada a ocorrências recorrentes compatíveis. O motor não usa data de criação como horário real de execução e não associa automaticamente ativos sem de-para conhecido. O farol é do status SAP; a indicação de confiança é independente. Sessões JSON da versão anterior são aceitas e seus vínculos são preservados.

## Farol

- Vermelho: não há OS associada, ou alguma OS anteriormente vinculada não está na IW38 atual.
- Laranja: parada encerrada, com OS associada, mas pelo menos uma OS ainda não está em 6RTC.
- Verde: todas as OS vinculadas presentes na IW38 possuem 6RTC.
- Cinza: OS aberta em parada ainda ativa ou situação de término a confirmar.

O maior horário de fim no CSV é tratado como possível corte da extração. É necessário confirmar seu significado. O campo “Existe txt.descr.” da IW38 não prova presença de relatório, e datas de execução podem estar vazias.

## Privacidade e publicação

O repositório e o Pages não recebem as bases de paradas e ordens, relatórios, exceções do de-para ou vínculos reais. A leitura CSV/XLSX e o cruzamento ocorrem no navegador; não há transmissão de arquivos, scripts externos nem armazenamento automático de dados operacionais. Tema e densidade são preferências locais não operacionais. Os arquivos de sessão/CSV exportados contêm informações operacionais e precisam ser guardados em local corporativo autorizado.

O workflow publica apenas index.html e os arquivos da pasta assets (CSS e licenças; logotipo embutido no HTML). GitHub Pages deve estar configurado em Settings → Pages → Source: GitHub Actions.

## Limitações da primeira versão

Leitura de XLSX OOXML comum, não criptografado, em navegador moderno com DecompressionStream. Alternativa: CSV. A aplicação não possui autenticação, colaboração em tempo real, gravação no SAP, comprovação do conteúdo do relatório SAP ou atualização automática. A ausência de uma ordem em um export parcial não prova que ela inexista no SAP.

## De-para padrão

70 equivalências MS4M × SAP incorporadas ao HTML, incluindo os 43 ativos da base de teste e outros ativos deduzidos pelo padrão de modelo e número de frota do cadastro. PC950 e PC980 foram confirmadas pelo responsável. O cadastro não inclui dados de paradas ou ordens.
