---
title: Release Notes (pt-BR)
nav_order: 2
---

> **A série 3.7.x está descontinuada.** Ela não terá novas versões; atualize para a série 3.8.x, que inclui todas as correções da 3.7.x e a nova interface gráfica.

# Versão 3.8.11

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.11-setup.exe)

## Correções

- As restrições elétricas (`restricao-eletrica.csv`) que terminam em dezembro agora deixam de valer após o seu último mês. Antes, o último limite permanecia ativo até o fim do estudo.
- Uma execução sem o arquivo `nwsddp.OPT` agora usa as mesmas opções padrão mostradas na interface gráfica. `CARP`, `CMNT`, `NSIM` e `NFIO` tinham padrões diferentes, e o mesmo deck podia gerar um caso diferente.
- O log de execução agora mostra a descrição correta das opções de dois valores (ex.: `NSIM`) e informa quando nenhum arquivo de opções foi encontrado.


# Versão 3.8.9

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.9-setup.exe)

## Atualizações

- Adiciona MDC para PMO 2026/12.


# Versão 3.8.8

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.8-setup.exe)

## Atualizações

- A opção de converter a curva de aversão ao risco (CAR) em restrições de conjunto de reservatórios (`RCAR`, SDDP 16.1) passa a vir habilitada por padrão. Opções de execução já salvas não são alteradas.


# Versão 3.8.7

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.7-setup.exe)

## Atualizações

- O `nwsddp.exe` executado fora da interface (por exemplo, por um script) passa a usar as opções de execução salvas pela interface (`%APPDATA%\PSR\NwSddp3\nwsddp.OPT`, ou a pasta em `NWSDDP_USERDIR`) quando o diretório de trabalho não tem `nwsddp.OPT`. O arquivo de opções efetivamente lido aparece no log da execução.


# Versão 3.8.6

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.6-setup.exe)

## Correções

- Restrições elétricas (`restricao-eletrica.csv` → `genctr.dat`): os termos de fluxo de intercâmbio (`ener_interc`) voltam a receber coeficiente -1 quando o sentido no NEWAVE é oposto ao da interconexão no SDDP (De → Para).
- Agrupamentos de intercâmbio (`AGRINT.DAT`): mesma correção para os coeficientes das interconexões de cada grupo.
- Requer o PSR Factory 5.0.0b189 ou mais recente.


# Versão 3.8.5

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.5-setup.exe)

## Correções

- Instalador: quando um antivírus bloqueia um executável, a mensagem de erro agora mostra o motivo (código de erro do Windows) e avisa quando o antivírus removeu o arquivo durante a extração.


# Versão 3.8.4

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.4-setup.exe)

## Correções

- Interface: a verificação de atualizações volta a encontrar novas versões do NwSddp 3.x (a 3.8.2 e a 3.8.3 não eram oferecidas), e uma linha mais nova (3.9) é oferecida separadamente, depois de qualquer atualização da linha instalada.
- Requer o PSR Factory 5.0.0b187 ou mais recente.


# Versão 3.8.3

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.3-setup.exe)

## Correções

- Interface: a janela de licença do PSR Factory dimensiona os botões conforme o texto e aumenta para acomodá-los, de modo que os textos não ficam mais cortados com a escala de exibição do Windows (125%, 150%) ou em português e espanhol.


# Versão 3.8.2

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.2-setup.exe)

## Correções

- NEWAVE 31 (PMO 11/2026): usinas de regulação diária e semanal (D/S) que passaram a ter faixa de volume no HIDR.DAT continuam a fio d'água, em um volume de referência, em vez de ganhar armazenamento e reduzir o coeficiente de produção. O volume é a média no estudo do VOLUMES-REFERENCIA.CSV, quando varia, ou o volume de referência do HIDR.DAT. Vale com a opção NFIO (ligada por padrão); VOLMIN/VOLMAX no MODIF.DAT têm precedência.


# Versão 3.8.1

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.1-setup.exe)

## Correções

- Suporte ao formato do HIDR.DAT do NEWAVE 31 (PMO 11/2026), com registros maiores e sem os polinômios de jusante: estes passam a ser lidos do POLINJUS.CSV.
- Cálculo mais preciso do polinômio cota x área.


# Versão 3.7.31

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.7.31-setup.exe)

## Correções

- Suporte ao formato do HIDR.DAT do NEWAVE 31 (PMO 11/2026), com registros maiores e sem os polinômios de jusante: estes passam a ser lidos do POLINJUS.CSV.
- Cálculo mais preciso do polinômio cota x área.


# Versão 3.8.0

🔗 [Download](https://www.psr-inc.com/app/link/?t=d&f=nwsddp-3.8.0-setup.exe)

## Novidades

- Nova interface gráfica.
- A instalação não exige mais permissões de administrador.


# Versão 3.7.30

## Novidades

- Adiciona janela de diagnóstico de problemas de licença.


# Versão 3.7.29

## Correções

- Corrige tratamento de arquivos MDC pela interface.
- Mantém configurações de versões anteriores do conversor.


# Versão 3.7.28

## Correções

- Corrige erro de execução na leitura das cargas adicionais (C_ADIC.DAT): o limite de cargas adicionais passou de 30 para 200, e registros inconsistentes (cargas além do limite, subsistemas não cadastrados, anos fora do horizonte do estudo ou linhas mal formatadas) passam a ser ignorados com aviso, sem interromper a conversão.


# Versão 3.7.27

## Correções

- Corrige a importação de decks da CCEE a partir do PMO de 09/2026, que deixam em branco no PATAMAR.DAT os meses anteriores ao início do estudo (fatores de intercâmbio e de usinas não simuladas).
- Corrige a leitura de arquivos do NEWAVE gravados com codificações de texto diferentes (UTF-8 ou Latin-1), como o DGER.DAT do PMO de 09/2026.
- Corrige o ano final da conversão das retiradas para irrigação, que passa a ser obtido do número de anos de estudo do DGER.DAT do NEWAVE.

## Novidades

- Adiciona nova opção (HTAB, desativada por padrão) para gerar a tabela armazenamento x turbinamento máximo, representando a perda de potência disponível por deplecionamento dos reservatórios como no NEWAVE.
- Adiciona MDC do PDE 2035.


# Version 3.7.25

## Correções

- Adiciona validação de dados errados no modif.dat e exph.dat.


# Version 3.7.22

## Correções

- Corrige conversão de usinas tipo EE (existentes com expansão planejada) com máquinas desativadas através do campo NUMMAQ do MODIF.dat.

## Novidades

- Adiciona nova opção para converter as unidades da geração mínima das usinas térmicas de MW para %.


# Versão 3.7.21

## Correções

- Corrige conversão do ADTERM para que a usina must-run tenha capacidade definida no inicio do estudo.


# Versão 3.7.20

## Atualizações

- Adiciona MDC para PMO 2026/02+.

- Converte dados do ADTERM - termicas must-run criadas para representar periodo de lag com geração forçada.

## Correções

- Corrige conversão das restrições elétricas (restricoes-eletricas.csv):

  - Considera a duração dos patamares no cálculo do limite.


# Versão 3.7.19

## Correções


- Corrige conversão das restrições elétricas (restricoes-eletricas.csv):

  - Considera o sentido da interconexão ao definir os coeficientes da restrição genérica;

  - Considera o valor médio dos patamares na definição dos limites.



# Versão 3.7.17

## Correções

- Corrige conversão de dados de irrigação e consideração da irrigação definida no arquivos de modificação de cadastro.


# Versão 3.7.15

## Atualizações

- Opção de corrigir vazões incrementais negativas utilizando o histórico completo selecionada por padrão.


# Versão 3.7.14

## Correções

- Corrige conversão de dados de irrigação.
- Corrige leitura dos dados de irrigação do PDE34.

## Atualizações

- Opção de correção de vazões negativas considerando o histórico completo ativada por padrão.


# Versão 3.7.13

## Correções

- Corrige a leitura de `restricao-eletrica.csv` com encoding UTF-8 e caracteres acentuados.


# Versão 3.7.12

## Atualizações

- Adiciona MDC para PMO 2025/03.


# Versão 3.7.11

## Correções

- Corrige erro na leitura do arquivo clast na etapa de patch.


# Versão 3.7.10

## Atualizações

- Adiciona MDC para PMO 2025/02.


# Versão 3.7.8

## Correções

- Corrige leitura da modificação tipo `VOLMIN` quando o volume mínimo especificado supera o volume máximo de cadastro da usina.

- Correção na leitura de modificações `VOLCOTA` e `COTAREA` para aceitar comprimento variavel.

- Correção nos limites das restrições elétricas.

## Atualizações

- Adiciona MDC para PMO 2025/01.


# Versão 3.7.7

## Correções

- Corrige leitura da modificação `VOLCOTA` de hidrelétricas.


# Versão 3.7.6

## Correções

- Correção na leitura de dados de sistemas e classe de combustíveis de casos PDE.


# Versão 3.7.5

## Atualizações

- Altera opções default do SDDP para que se utilizem todos os blocos na política.
- Correção na falta do indices.csv.


# Versão 3.7.4

## Atualizações

- Suporte ao novo formato de restrições elétricas - convertidas em restrições genéricas.
- Suporte ao novo formato de polinomio de jusante - entretanto ainda não utilizadas.
- Suporte a modificação de turbinamento mínimo e máximo TURBMINT/TURBMAXT.
- Por padrão irá corrigir todo o histórico de vazões.


# Versão 3.7.3

## Correções

- Correção na leitura de caso.dat.
- Correção na leitura do CONFT.dat quando houver usinas tipo NC.
- Atualização do MDC para PMO 2024/05 com anos adicionais de Belo Monte.


# Versão 3.7.2

## Correções

- Aumenta o número de cargas adicionais para 30.


# Versão 3.7.1

## Correções

- Aumenta número máximo de anos para 30.


# Versão 3.7.0

## Correções

- Corrige bug na conversão de preços de combustível quando o ultimo mês está em branco

- Corrige erro na leitura de modificações `COTAREA`

- Corrige erro na leitura de modificações de preço de combustível com valor igual a `0`

- Corrige capacidade instalada inicial de térmicas (`cterm*.dat`) quando há expansão.


# Versão 3.6.17

## Correções

* Corrige bug na geração de custos de combustíveis quando mês final no clast está em aberto.

* Corrige erro ao ler modificação `COTAREA`

* Corrige erro ao ler modificaçao de custo de combustível com valor `0`

* Corrige potencia instalada de cadastro de usina térmica (`cterm*.dat`) com expansão.


## Atualizações

* Adiciona opção para leitura dos polinomios de jusante do decomp (`polinjus.dat`)

* Adiciona opção para utilizar dados de fator de capacidade instalada de renováveis configurado no MDC.

* Adiciona arquivo de modificação de cadastro do PMO de maior de 2024.