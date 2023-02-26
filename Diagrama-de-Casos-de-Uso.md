![](https://cdn.discordapp.com/attachments/891495312785559589/1079420344609292418/Diagrama_sem_nome.drawio_1.png)

***

## **Processos dos Atores**

### Cliente

Realiza Cadastro, Consulta catálogo, Realiza pagamento.

### Proprietário

Realiza Cadastro pessoal e do veículo, consulta status do cadastro e se há pedidos.

### Funcionário

Chega cadastro do cliente e proprietário, adiciona veículo ao catálogo, bloqueia o cadastro do cliente e proprietário caso aconteça alguma divergência, informa ao cliente se o carro solicitado encontra-se disponível, notifica status do pedido ao proprietário, notifica o cliente quando o aluguel está próximo de encerra, transfere o dinheiro do aluguel para o proprietário, aciona setor jurídico caso o cliente não responde para confirmar a devolução do veículo.

***

# Especificação | UC001 Realizar Pedido

## Identificação

> UC001 - Realizar Pedido

## Função

> O Cliente solicita um carro em função do catálogo.

## Atores

> Cliente

## Pré-condição

> 1. Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, modelo do veículo, cor do veículo, valor do aluguel diário do veículo, ano do veículo, CPF do cliente, Nome do cliente, endereço do cliente, número de contato do cliente, dia de início, dia de término, disponibilidade do veículo, número do pedido, dias de aluguel, disponibilidade do veículo.

> 2. CPF do cliente em dia com o SERASA.

## Pós-condição

> Pedido selecionado com sucesso.

## Fluxo Principal

> 1. Sistema solicita os dados referentes ao veículo (marca, ano e modelo do veículo).
> 2. Cliente informa os dados acima.
> 3. Sistema informa catálogo de carros filtrado pelas informações do cliente (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo).
> 4. Cliente Seleciona o veículo desejado.
> 5. Sistema solicita confirmação do pedido ao cliente (número do pedido, dias de aluguel, valor, dia de início).
> 6. Cliente confirma pedido. [FS001]
> 7. Sistema informa status do pedido (Nome do Proprietário do veículo, CPF do Proprietário do veículo, número da placa do veículo, marca do veículo, cor do veículo, valor do aluguel diário do veículo, pedido em análise esperando confirmação da empresa).

## Fluxos Secundário [FS001]

> Cliente decide alterar pedido.
> Seleciona botão home para refazer pedido.

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.

# Especificação | UC021 Realizar Cadastro Proprietário

## Identificação
> UC021 - Realizar Cadastro Proprietário

## Função
> O proprietário cadastra suas informações pessoais e seu veículo no sistema.

## Atores
> Proprietário

## Pré-condição
> 1. Titular da conta possuir todos os dados exigidos e acesso a internet.
> 2. Veículo estar regularizado junto ao orgão responsavel no país.

## Pós-condição
> Cadastro pessoal realizado com sucesso.
> Cadastro veículo realizado com sucesso.

## Fluxo Principal
> 1. Sistema solicita dados pessoais.
> 2. Titular preenche dados pessoais.
> 3. Sistema consulta se informações estão corretas e se existe CPF. [FS002]
> 4. Sistema solicita dados veículares.
> 5. Titular preenche dados do veículo.
> 6. Sistema informa que conta foi ativada com sucesso.

## Fluxos Secundário [FS002]
> Titular preenche informações incorretas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC022 Realizar Cadastro Cliente

## Identificação
> UC002 - Realizar Cadastro Proprietário

## Função
> O cliente cadastra suas informações pessoais no sistema.

## Atores
> Cliente

## Pré-condição
> 1. Titular da conta possuir todos os dados exigidos e acesso a internet.

## Pós-condição
> Cadastro pessoal realizado com sucesso.

## Fluxo Principal
> 1. Sistema solicita dados pessoais.
> 2. Titular preenche dados pessoais.
> 3. Sistema consulta se informações estão corretas e se existe CPF. [FS003]
> 4. Sistema informa que conta foi ativada com sucesso.

## Fluxos Secundário [FS003]
> Titular preenche informações incorretas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC003 Pagamento

## Identificação
> UC003 - Pagamento

## Função
> O cliente realiza um pagamento referente ao aluguel contratado via PayPal.

## Atores
> Cliente
> PayPal

## Pré-condição
> 1. Contrato de aluguel já tenha sido finalizado.

## Pós-condição
> Pagamento realizado com sucesso.

## Fluxo Principal
> 1. Cliente insere os dados para o pagamento
> 2. PayPal verifica e executa o pagamento. [FS005]
> 3. Sistema da baixa no pagamento.

## Fluxos Secundário [FS005]
> Cliente não realiza pagamento.
> Aluguel cancelado

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC004 Verificar pedido

## Identificação
> UC004 - Verificar pedido

## Função
> O proprietário checa se existe algum pedido de aluguel para seu veículo.
> O funcionário também tem autonomia para checar pedidos em qualquer proprietário.

## Atores
> Funcionário
> Proprietário

## Pré-condição
> 1. Proprietario tenha cadastro ativo.
> 2. Veículo esteja com cadastro ativo.
> 3. Proprietário e funcionário estejam corretamente logados no sistema.

## Pós-condição
> Consulta em suposto pedido ré realizado com sucesso.

## Fluxo Principal
> 1. Proprietario/Funcionario fazem login no sistema. [FS006]
> 2. Proprietario/Funcionario acessam a consulta de pedidos.
> 3. Sistema consulta possíveis pedidos.
> 4. Sistema informa pedidos disponíveis.

## Fluxos Secundário [FS006]
> Proprietario/Funcionarionão não conseguem realizar login.
>> Caso proprietario/funcionarionão não consiga realizar o login, o sistema trava inpedindo por alguns segundos novas tentativas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC005 Verificar cadastro

## Identificação
> UC005 - Verificar cadastro

## Função
> O proprietário confere se o sistema não deixou nenhum erro relacionado a entrada de dados do cadastro.

## Atores
> Funcionário

## Pré-condição
> 1. Proprietario tenha cadastro ativo.
> 2. Cliente tenha cadastro ativo.
> 3. Funcionário esteja corretamente logado no sistema.

## Pós-condição
> Cadastro permanece correto ou é modificado.

## Fluxo Principal
> 1. Funcionario fazem login no sistema. [FS007]
> 2. Funcionario acessam o cadastro.
> 3. Funcionari checa informações.

## Fluxos Secundário [FS007]
> Funcionarionão não conseguem realizar login.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC006 Notificação do término do Aluguel

## Identificação
> UC006 - Notificar termino aluguel

## Função
> O funcionario checa se todos os alugueis em atraso ou proximos de atrasar ja foram notificados pelo sistema.

## Atores
> Funcionário

## Pré-condição
> 1. Aluguel ter sido realizado com sucesso.
> 2. Veículo ainda esteja em posso do cliente.
> 3. Data final esteja próxima ou vencida.

## Pós-condição
> Cliente é notificado por algum meio de comunicação cadastrado sobre data de vencimento e situação atual.

## Fluxo Principal
> 1. Funcionario fazem login no sistema. [FS008]
> 2. Funcionario acessa o sistema.
> 3. Funcionario notifica cliente.
> 4. Cliente confirma. [FS009]

## Fluxos Secundário [FS008]
> Funcionarionão não conseguem realizar login.

## Fluxos Secundário [FS009]
> Cliente não responde, encaminhar para setor jurídico.

## Extensões
> UC008 - Acionar setor jurídico

## Inclusões
> UC007 - Realizar Pagamento ao Proprietário.

# Especificação | UC007 Realizar Pagamento ao Proprietário

## Identificação
> UC007 - Realizar pagamento ao proprietário

## Função
> O sistema aciona o PayPal para depositar o dinheiro na conta do Proprietário.

## Atores
> PayPal

## Pré-condição
> 1. O prazo do aluguel se encerrou.
> 2. Dados bancários do proprietário estejam corretos.

## Pós-condição
> PayPal informa que o dinheiro foi depositado com sucesso.

## Fluxo Principal
> 1. Sistema registra os dados do proprietário para fazer o pagamento.
> 2. Sistema envia os dados para o PayPAl.
> 3. PayPal confirma a transação.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC008 Acionar Setor Jurídico

## Identificação
> UC008 - Aciona setor Jurídico

## Função
> O sistema faz uma requisição ao Serasa.

## Atores
> Serasa

## Pré-condição
> 1. O prazo do aluguel se encerrou.
> 2. Se perde o contato do cliente.

## Pós-condição
> Serasa confirma pedido.

## Fluxo Principal
> 1. Sistema prepara requisição para o Serasa
> 2. Serasa confirma requisição.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.