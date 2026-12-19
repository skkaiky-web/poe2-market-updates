# Mercado PoE2

Consulte o valor do seu baú em **Orbes Divinos (div)** e compare rotas de troca na Casa de Câmbio do **Path of Exile 2**. O programa usa o seu saldo para mostrar o que entregar, quanto receber e quantas ordens cada rota exige.

**[Baixar o instalador para Windows x64](https://github.com/skkaiky-web/poe2-market-updates/releases/latest/download/Instalar-MercadoPoE2.exe)** · [Ver a versão mais recente](https://github.com/skkaiky-web/poe2-market-updates/releases/latest) · [Guia de uso](#como-usar)

Você pode baixar e atualizar o programa sem conta no GitHub. As trocas são feitas por você dentro do jogo.

## Como baixar e instalar

1. Abra a [página da versão mais recente](https://github.com/skkaiky-web/poe2-market-updates/releases/latest).
2. Em **Assets**, clique em **Instalar-MercadoPoE2.exe**. Os arquivos *Source code* não instalam o programa.
3. Execute o arquivo e confirme a instalação para o seu usuário do Windows.
4. Ao terminar, clique em **Sim** para abrir o Mercado PoE2. O painel abre no navegador padrão e o programa fica na bandeja do Windows.
5. Nas próximas vezes, use o atalho **Mercado PoE2** na Área de Trabalho ou no menu Iniciar.

O instalador não tem assinatura digital. Para conferir o download, abra o PowerShell na pasta onde salvou o arquivo, execute `Get-FileHash .\Instalar-MercadoPoE2.exe -Algorithm SHA256` e compare o resultado com o SHA-256 da release. Se os valores forem diferentes, não execute o arquivo.

## Como usar

> As imagens usam saldos e ofertas fictícios para demonstrar uma rota de 4 para 5 Divinos. Clique em qualquer captura para ampliá-la.

### 1. Escolha a liga e os preços

Confira a liga no topo do painel **antes de preencher o saldo**. A troca de liga limpa os saldos e as ofertas atuais. Selecione **poe.ninja** ou **PoE2Scout** como fonte de preços e confira quando os dados foram atualizados.

![Painel com a liga Standard, a fonte poe.ninja e a aba Capital e baú aberta no botão Importar prints ou editar](guia/painel.png)

### 2. Cadastre seu capital

Abra **Capital e baú → Importar prints ou editar**. Escolha a forma mais prática para você.

- **Pelo print** — Abra uma aba do baú no jogo e capture a aba inteira, sem cobrir os itens. Em **Ler capital do print**, arraste a imagem ou cole com **Ctrl + V**. Confira as quantidades e clique em **Preencher saldo**.
- **Manualmente** — Informe as quantidades e o ouro disponível. Para incluir algo que ainda não aparece, procure o nome em inglês em **Outra moeda ou item** e clique em **Adicionar item**.

Revise os valores e clique em **Salvar capital**. O rastreador e as oportunidades usam o mesmo saldo. Itens sem cotação continuam no inventário e ficam fora do total estimado.

![Editor de capital com Escolher imagens no alto, 4 Divine Orb preenchidos e Salvar capital no canto inferior direito](guia/capital.png)

<details>
<summary><strong>Como ler várias abas pela janela do jogo</strong></summary>

1. No Chrome ou Edge, abra **Capital e baú** com o modo de quantidades ativo.
2. Expanda **Sincronizar pela janela do PoE2** e clique em **Compartilhar janela**.
3. Selecione somente a janela do jogo. Deixe o painel aberto e passe pelas abas do baú, mantendo cada uma inteira e visível por cerca de cinco segundos.
4. Clique em **Parar sincronização** e revise as quantidades reconhecidas antes de aplicar.

![Sincronização pela janela do PoE2 com revisão manual ativada por padrão e botão Compartilhar janela](guia/janela.png)

A leitura acontece localmente e só alcança as abas visíveis. Você pode manter o baú privado. Corrija manualmente os itens esgotados e as pilhas que o leitor não reconhecer.

</details>

### 3. Encontre uma oportunidade

1. Abra **Oportunidades** e procure **Maior ganho com poucas ordens**.
2. Ajuste **Máximo de ordens** e **Ganho mínimo em div**. Marque **Terminar em Divine** se quiser receber Divinos no fim da rota.
3. Selecione uma rota e leia o passo a passo. Compare o ganho total, o ganho por ordem e o capital necessário.
4. No jogo, confira **Trocas disponíveis**, estoque e custo em ouro de cada etapa. As **Trocas concorrentes** mostram pedidos de outros jogadores e podem não ter comprador imediato.

No exemplo, o limite de **3 ordens** e o ganho mínimo de **0,1 div** deixam uma rota de **+1 div**. O cartão amarelo mostra a sequência e o ganho médio por ordem.

![Oportunidade selecionada de Divine Orb para Chaos Orb, Saga de Uhtred e de volta a Divine Orb](guia/rota.png)

> **Atenção:** as médias históricas servem para encontrar ideias de troca. O preço e o estoque podem mudar antes da última ordem. Ganho estimado não é lucro garantido.

### 4. Simule antes de gastar

Em **Simulador**, cadastre cada troca no sentido em que pretende executá-la. Informe quanto você entrega e recebe por lote, quantos lotes estão disponíveis e o custo em ouro.

**Exemplo hipotético com a Saga de Uhtred**

| Ordem | Você entrega | Você recebe |
| --- | --- | --- |
| 1 | 4 Divinos | 80 Orbes do Caos |
| 2 | 80 Orbes do Caos | 8 Sagas de Uhtred |
| 3 | 8 Sagas de Uhtred | 5 Divinos |

Para reproduzir a primeira linha, escolha **Divine Orb** em **Eu tenho** e **Chaos Orb** em **Eu quero**. Preencha **4** em **Entrego por lote**, **80** em **Recebo por lote** e **1** em **Lotes disponíveis**. Informe o ouro e clique em **Salvar direção**. Repita para as outras duas linhas.

![Simulador com as três direções salvas, 500 de ouro por lote e alocação sugerida de 1.500 de ouro](guia/simulador.png)

Se as três ordens forem concluídas nessas taxas, você termina com **5 div** depois de investir **4 div**. O ganho bruto é de **1 div**, antes do custo em ouro. Se a última troca só pagar 4 div, o ganho bruto cai a zero.

### 5. Acompanhe e registre o resultado

Abra **Detalhes → Acompanhar** na rota escolhida. Faça cada ordem no jogo e registre as quantidades executadas no painel. Ao terminar, atualize o saldo em **Capital e baú** e anote o investimento e o resultado líquido no **Diário**.

| 1. Inicie o acompanhamento | 2. Registre cada troca |
| --- | --- |
| ![Botão Acompanhar no fim dos detalhes, após a terceira ordem](guia/ordem.png) | ![Primeira ordem com Marcar criada e Registrar execução](guia/executar.png) |
| Role até a última ordem e clique em **Acompanhar**. | Depois de criar a ordem no jogo, clique em **Marcar criada**. Use **Registrar execução** quando a troca ocorrer. |

## O que você encontra em cada aba

| Aba | Para que serve |
| --- | --- |
| **Capital e baú** | Consultar o patrimônio, filtrar itens por categoria, comparar registros e importar quantidades por imagem, CSV ou JSON. |
| **Oportunidades** | Comparar rotas por ganho e número de ordens, inclusive conversões por moedas intermediárias até Divine. |
| **Mercado** | Pesquisar pares de troca, consultar gráficos e marcar favoritos. |
| **Ciclos históricos** | Explorar sequências de trocas com base nos preços e volumes anteriores. |
| **Simulador** | Testar as ofertas e os custos que você viu no jogo. |
| **Diário** | Acompanhar resultados por dia, semana e mês e conferir o retorno sobre o investimento. |
| **Ajustes** | Revisar preferências e verificar atualizações. |

## Dúvidas frequentes

**Por que não apareceu nenhuma oportunidade?**

Confira a liga, o horário das cotações e o saldo disponível depois da reserva e dos limites. Uma rota pode exigir mais capital ou mais ordens do que você permitiu. A seção **Para acompanhar** pode mostrar lotes que ainda ultrapassam o orçamento.

**Como atualizar sem perder o saldo?**

A instalação padrão verifica novas versões ao abrir e a cada seis horas, quando a atualização automática está ativa. Para consultar agora, use **Ajustes → Verificar agora**. Durante uma operação em acompanhamento, a atualização aguarda. Para atualizar manualmente, saia pela bandeja e execute o instalador novo na mesma conta do Windows, sem desinstalar a versão anterior.

**Fechei o navegador. Como volto ao painel?**

Procure o ícone do Mercado PoE2 na bandeja do Windows e escolha **Abrir**. Para encerrar o programa por completo, escolha **Sair**.

**Preciso compartilhar meus dados?**

Cada instalação usa seus próprios dados locais. O programa consulta serviços externos para obter preços e atualizações. Mantenha o mesmo perfil do navegador para acessar os perfis e o histórico visual do baú. Não publique seu banco de dados, configurações ou capturas com informações pessoais.
