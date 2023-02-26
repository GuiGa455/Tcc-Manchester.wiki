![](https://cdn.discordapp.com/attachments/891495312785559589/1079420344609292418/Diagrama_sem_nome.drawio_1.png)

***

## **Processos dos Atores**

### Enfermeiro

Realiza Cadastro e Realiza consulta.

### Médico

Realiza Cadastro, Realiza consulta e Atualiza dados.

### Especialista

Realiza Cadastro e Analisa arvores.

***

# Especificação | UC001 Realizar Consulta

## Identificação

> UC001 - Realizar Consulta

## Função

> O Enfermeiro/Médico por intermédio da condição do paciente faz o pré-diagnóstico de risco do mesmo.

## Atores

> Enfermeiro e Médico

## Pré-condição

> Sintomas do paciente.

## Pós-condição

> Classifica o risco do paciente.

## Fluxo Principal

> 1. Enfermeiro/Médico solicita os sintomas do paciente.
> 2. Paciente informa os dados para o médico.
> 3. Médico insere os dados na plataforma
> 4. Plataforma informa o risco do paciente

## Extensões

> Nenhuma.

## Inclusões

> Nenhuma.

# Especificação | UC002 Realizar Cadastro

## Identificação
> UC021 - Realizar Cadastro

## Função
> O Enfermeiro/Médico/Especialista informa seus dados para cadastro baseado no seu CPF.

## Atores
> Enfermeiro/Médico/Especialista

## Pré-condição
> Enfermeiro/Médico/Especialista informa seu CPF, nome, endereço, contato e registro que permite exercer a função.

## Pós-condição
> Cadastro realizado com sucesso.

## Fluxo Principal
> 1. Sistema solicita dados pessoais.
> 2. Enfermeiro/Médico/Especialista preenche dados pessoais.
> 3. Sistema consulta se informações estão corretas e se existe CPF. [FS002]
> 4. Sistema consulta se informações estão corretas e se existe Registro. [FS002]
> 5. Sistema informa que conta foi ativada com sucesso.

## Fluxos Secundário [FS002]
>  Enfermeiro/Médico/Especialista preenche informações incorretas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC003 Analisar Arvores

## Identificação
> UC003 - Analisar Arvores

## Função
> O especialista consulta as arvores geradas pela plataforma.

## Atores
> Especialista

## Pré-condição
> Sistema verifica se o especialista pode acessar as arvores geradas.

## Pós-condição
> Gera um download das arvores para o especialista.

## Fluxo Principal
> Sistema analisa se o especialista tem acesso as arvores [FS005]
> Sistema faz dowload das arvores

## Fluxos Secundário [FS005]
> Especialista não tem direito a acessar as arvores.
> Consulta cancelada

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.

# Especificação | UC004 Atualizar dados

## Identificação
> UC004 - Atualziar dados

## Função
> O Médico insere dados do novo paciente no banco de dados e médico insere nova coluna de doença no banco de dados.

## Atores
> Médico

## Pré-condição
> Médico tem cadastro ativo.
> Médico insere dados.

## Pós-condição
> Dados inseridos com sucesso.

## Fluxo Principal
> 1. Médico faz login no sistema. [FS006]
> 2. Médico escolhe se vai inserir paciente ou doença no sistema.
> 3. Médico insere dados
> 4. Sistema informa que os dados foram salvos.

## Fluxos Secundário [FS006]
> Médico não conseguem realizar login.
>> Caso Médico não consiga realizar o login, o sistema trava inpedindo por alguns segundos novas tentativas.

## Extensões
> Nenhuma.

## Inclusões
> Nenhuma.