# D-1 Intelligence — protótipo 0.2

Mesa de trabalho para reunião diária de manutenção. Aplicação estática, sem backend e sem dependência de bibliotecas externas.

## Uso

1. Importe **Ocorrências CSV** do BI de disponibilidade (MS4M), e **IW38 XLSX** do SAP. O CSV da IW38 também é aceito.
2. Selecione a data inicial. A janela tem 24 horas, de 17h30 até 17h30 do dia seguinte. Ocorrências que começaram antes e interceptam a janela aparecem no primeiro grupo.
3. Selecione a ocorrência nas duas colunas. Use **Vincular OS** para escolher todas as ordens que de fato pertencem ao evento. As sugestões de TAG e similaridade são apenas candidatas. O botão **Sugestões fortes** permite confirmar um lote, sem confirmar automaticamente.
4. Use **Tratativa / relatório** para registrar o estado real da parada, falha identificada, ação, eventual OS principal e rascunho de relatório por ordem. O SAP continua sendo a fonte oficial: criar notas e ordens, lançar relatórios e alterar status é feito no SAP. Reimporte a IW38 após atualizações.
5. O de-para padrão incorporado ao código é aplicado automaticamente. Use **De-para ativos** apenas para ajustar exceções ou ativos sem equivalência. As associações de OS continuam sujeitas à validação de escopo.
6. Use **OS sem vínculo** para revisar as ordens importadas sem associação; nem toda ordem exige parada de máquina.
7. Antes de fechar/recarregar a aba, salve a sessão JSON. Ela preserva vínculos, mapa de TAGs, estado de parada e relatórios locais (não as bases importadas). Em outra reunião, restaure a sessão e importe as bases atuais. O CSV de tratativas pode ser exportado para registro da reunião.

## Farol

- Vermelho: não há OS com vínculo confirmado, ou alguma OS anteriormente vinculada não está na IW38 atual.
- Laranja: parada encerrada, com vínculo confirmado, mas pelo menos uma OS ainda não está em 6RTC.
- Verde: todas as OS vinculadas presentes na IW38 possuem 6RTC.
- Cinza: OS aberta em parada ainda ativa ou situação de término a confirmar.

O maior horário de fim no CSV é tratado como possível corte da extração. É necessário confirmar seu significado. O campo “Existe txt.descr.” da IW38 não prova presença de relatório, e datas de execução podem estar vazias.

## Privacidade e publicação

O repositório e o Pages não recebem as bases, relatórios, de-para confirmado ou vínculos reais. A leitura CSV/XLSX e o cruzamento ocorrem no navegador; não há transmissão de arquivos, scripts externos nem armazenamento automático. Os arquivos de sessão/CSV exportados contêm informações operacionais e precisam ser guardados em local corporativo autorizado.

O workflow publica apenas index.html. GitHub Pages deve estar configurado em Settings → Pages → Source: GitHub Actions.

## Limitações da primeira versão

Leitura de XLSX OOXML comum, não criptografado, em navegador moderno com DecompressionStream. Alternativa: CSV. A aplicação não possui autenticação, colaboração em tempo real, gravação no SAP, comprovação do conteúdo do relatório SAP ou atualização automática. A ausência de uma ordem em um export parcial não prova que ela inexista no SAP.

## De-para padrão

70 equivalências MS4M × SAP incorporadas ao HTML, incluindo os 43 ativos da base de teste e outros ativos deduzidos pelo padrão de modelo e número de frota do cadastro. PC950 e PC980 foram confirmadas pelo responsável. O cadastro não inclui dados de paradas ou ordens.
