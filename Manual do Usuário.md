# Introdução

Ferramenta que faz o gerenciamento dos atendimentos e protocolos do setor de suporte ou SAC de uma organização, acessível para pequenas e médias empresas;

# Login

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Login/Login.png?raw=true">
</p>

Para entrar no sistema é necessário ter uma conta que pode ser cadastrada clicando no botão _“Cadastrar-se”_

## Cadastrar

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Login/LoginCadastrar.png?raw=true">
</p>

Todos os campos do cadastro são obrigatórios, caso tenha clicado no botão sem querer, pode voltar a tela principal de login clicando em _“Já tenho uma conta”_ ou se preferir pode entrar utilizando uma conta do _“Google”_;

Após preencher os campos o botão de cadastrar irá ficar verde indicando que está tudo correto e pode efetuar o cadastro, depois de efetuado o cadastro o usuário será redirecionado para a tela de _“Perfil do usuário”_ já dentro do sistema

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Login/LoginCadastrarPreenchido.png?raw=true">
</p>

## Entrar com o google

Para entrar com o google basta clicar no botão _“Entrar com o Google”_ logo irá abrir uma tela para você logar com a conta do google ou selecionar entre as contas já conectadas no dispositivo;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Login/LoginGoogle.png?raw=true">
</p>

Caso nunca tenha usado o sistema ou feito cadastro, o sistema automaticamente vai cadastrar o email utilizado, a foto de perfil do google e o nome para efetuar o cadastro;

Somente os dados da foto, email e nome é requerido, outros dados como telefone, endereço entre outros não são utilizados nem solicitados pelo sistema;

## Recuperar senha

Caso tenha esquecido a senha, basta preencher o campo de email na tela principal de login e clicar no botão _“Esqueci minha senha”_;

Será enviado um link para email informado para poder alterar a senha, após finalizar a alteração da senha basta entrar no sistema utilizando a senha nova;

# Perfil

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Perfil/Perfil.png?raw=true">
</p>

Ao entrar no sistema pela primeira vez irá abrir direto na tela de _“Perfil do usuário”_ onde aparecerá a foto de perfil, o nome do usuário, e-mail, um botão para salvar caso tenha feito alguma alteração nas informações, um botão para desativar a conta e um botão para alterar a senha;

Um pouco mais abaixo das informações do usuário, tem uma lista com os convites realizados para o funcionário, ou seja caso ele tenha sido convidado para fazer parte de alguma empresa aparecerá nesta lista;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Perfil/PerfilConvites.png?raw=true">
</p>

# Empresa

Após efetuar o login é necessário aceitar um convite de uma empresa ou criar a própria, para só depois poder usar o sistema;

Esta empresa é usada para poder gerenciar clientes, setores, funcionários, prioridades e protocolos, desta forma cada empresa tem seus próprios clientes, funcionários, prioridades e protocolos;

## Cadastrar empresa

Para realizar o cadastro click em _“Empresa”_ no menu lateral e em seguida preencha os campos de _“Razão social, Fantasia e CNPJ/CPF”_, sendo este último campo opcional;

Após preencher os dados o botão _“Salvar mudanças”_ ficará ativo e então os dados da empresa poderá ser salvo;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Empresa/Empresa.png?raw=true">
</p>

## Alterar/Desativar

A alteração dos dados é feita na mesma tela de cadastro, porém onde os campos estavam vazios agora estão preenchidos com os dados da empresa, basta alterar os dados e salvar as mudanças;

Caso não tenha nenhuma alteração ou algum valor informado for inválido o botão de _“Salvar mudanças”_ irá ficar desativado;

## Funcionário

Na aba de funcionários dentro da tela de empresa, mostra uma lista dos funcionários vinculados e funcionários que foram convidados e estão aguardando confirmação;

Nesta lista mostra o _“ID, Nome, Email, Setor, Cargo, ID Criador(quem convidou), Ações”_;

Na coluna de ações tem dois botões um para remover o funcionário da empresa e outro para alterar as informações do funcionário vinculado;

### Convidar funcionários

A realização de um convite é feita na tela de empresas na aba _“Funcionários”_, é preciso que informe o email de um funcionário para que seja realizado o convite, este funcionário que está sendo convidado tem que ter realizado o cadastro previamente, caso o usuário não tenha cadastro ou o email seja inválido o sistema irá retornar uma mensagem de que não encontrou o funcionário;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Empresa/EmpresaFuncionario.png?raw=true">
</p>

Após realizar o convite a coluna de setor irá ficar em branco até que o convidado aceite o convite, após o convidado aceitar o convite ele terá acesso às informações de protocolo e afins de acordo com o cargo informado;

### Aceitar convite

Para aceitar um convite basta clicar na foto de perfil no canto superior esquerdo e dentro da tela de perfil tem uma lista de convites pendentes, pode recusar ou aceitar, assim que aceitar o funcionário tem acesso às informações da empresa;

Caso recuse, o funcionário não irá aparecer na lista de funcionários vinculados a empresa;

### Alterar Funcionário

Para alterar funcionário clique no botão com ícone de lápis na lista de funcionários e altere o setor ou cargo, depois de alterar basta clicar em salvar;

## Setores

Setores São utilizados para passar o protocolo caso o protocolo não seja passado para um funcionário específico ele será passado para a fila de um setor;

Por padrão o sistema tem o setor _“Geral”_ que não pode ser alterado ou deletado, porém a empresa pode criar setores de acordo com sua necessidade;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Setor/Setor.png?raw=true">
</p>

Caso um setor seja excluído e tenha funcionários vinculado a este setor, os funcionários deste setor serão automaticamente movidos para o setor geral;

# Clientes

Clientes são as empresas ou pessoas, este cadastro serve para identificar quem a empresa está atendendo, vincular alguns contatos caso seja necessário e registrar os protocolos.

Para acessar a tela de clientes basta clicar em _“Clientes”_ no menu lateral, em seguida abrirá uma tela com a lista de clientes e os campos de _“Nome fantasia, Razão social, CPF/CNPJ”_ caso queira cadastrar um novo cliente, basta preencher os campos e clicar em gravar;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Cliente/Cliente.png?raw=true">
</p>

## Alterar/desativar

Na coluna de ações, tem um botão com um ícone de um lápis, ao clicar os campos do topo da lista são preenchidos com os dados do cliente e pode então ser alterados, finalizado a alteração basta clicar em gravar que os dados serão atualizados;

Como o sistema precisa guardar o registro do protocolo por tempo indeterminado, o cliente não pode ser excluído, porém para ele não aparecer no em outras telas como por exemplo a tela de protocolos, temos a opção de desativar o cliente.

## Contatos

Contatos são as pessoas da empresa, como por exemplo, na empresa X quando preciso de alguma informação eu falo com Y;

Para realizar um cadastro de contato, basta ir na aba contatos e preencher os campos de _“Nome, Email, Telefone, Cliente”_, apenas o _“Nome e Cliente”_ são obrigatórios, após preencher os campos clique em gravar e o contato já estará salvo;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Cliente/ClienteContato.png?raw=true">
</p>

Também é possível fazer a edição do contato clicando no lápis na coluna de ações ou excluir clicando na lixeira;

# Prioridades

Prioridades servem para ajudar a listar os protocolos, como por exemplo protocolos urgentes, aparecerá primeiro que protocolos importantes, que aparecerá primeiro que protocolos sem prioridade;

Para acessar o cadastro de prioridades basta clicar em “Prioridades” no menu lateral, em seguida abrirá uma tela tendo uma lista de prioridades;

Para cadastrar preencha o _“Nome e Ordem de importância”_, essa ordem de importância serve para ordenar o protocolo, quanto menor o número da ordem mais importante é o protocolo;(pode colocar números negativo caso necessário)

Por padrão o sistema vem com Duas prioridades já cadastradas que podem ser alteradas de acordo com a necessidade;

Na coluna de ações tem dois botões, _“Lápis”_ para alterar e _“Lixeira”_ para excluir;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Prioridade/Prioridade.png?raw=true">
</p>

# Protocolos

É onde fica registrado tudo sobre o atendimento realizado, organizados por ordem de prioridade, concluídos e que estão em uma fila de espera;

Podendo ser repassados para outros atendentes ou colocados em filas de espera;

Ao clicar em _“Protocolos”_ no menu lateral irá abrir uma tela com os campos para se cadastrar um novo protocolo e logo abaixo uma lista de protocolos ordenados de acordo com sua prioridade, data de previsão e código;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/Protocolo.png?raw=true">
</p>

Para _“Repassar, Observar, Editar, Concluir, Agendar”_, precisa clicar no botão de _“Informações”_ na coluna de ações;

## Cadastrar Protocolo

Logo acima da lista de protocolos temos os campos de _“Cliente, Pessoa Atendida e Motivo”_, após o preenchimento desses itens o botão criar ficará habilitado e então poderá ser realizada a criação do protocolo;

- Cliente: Empresa ou pessoa cadastrada no sistema que será atendida;
- Pessoa: A pessoa que entrou em contato solicitando o atendimento;
- Motivo: Porque entrou em contato

Após preencher os campos e clicar em gravar o sistema irá redirecionar para uma dela com detalhes do protocolo;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloDetalhe.png?raw=true">
</p>

Nessa tela de detalhe pode incluir mais informações como prioridade e previsão caso o atendimento precisa ser agendado ou seja algo que irá ser tratado em outro momento;

## Observações do Protocolo

Estando na tela de _“Detalhes do Protocolo”_ é possível escrever ou ver as observações clicando na aba _“Observações”_;

Na parte inferior temos um campo para escrever texto e também formata-lo caso necessário;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloObservando.png?raw=true">
</p>

Depois de observar click em _“Registrar”_ e a observação será registrada no protocolo;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloObservado.png?raw=true">
</p>

## Detalhes do Protocolo

Ao clicar em _“Protocolos”_ no menu lateral o sistema irá abrir uma lista dos protocolos do funcionário que está logado;

Para acessar os detalhes do protocolo basta clicar no botão com a letra `i` na listagem dos protocolos, este botão direciona para a seguinte tela:

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloDetalhe.png?raw=true">
</p>

Nesta tela é possível alterar _“Cliente, Pessoa Atendida, Motivo, Prioridade e Previsão”_, fora outras ações que são realizadas de acordo com as abas na qual está selecionada;

## Repasse

O repasse é usado para dois casos, colocar o protocolo em uma _“Fila de espera”_(próximo item) ou para passar para um funcionário específico;

Ao clicar na aba de _“Repasses”_, aparecerá um histórico de repesses do protocolo e dois campos a serem preenchidos para poder passar o protocolo para um atendente ou adicionar a fila;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloRepasse.png?raw=true">
</p>

### Passar para um atendente

Preencha os campos de _“Setor”_ e depois _“Funcionário”_, só será listados os funcionários vinculados ao setor selecionado;

Depois de preencher os campos click em criar e o repasse será realizado;

### Passar para “Fila de Espera”

Preencha apenas o campo de setor e o protocolo será enviado para a fila de espera onde todos os funcionários têm acesso a este protocolo;

## Fila de espera

A casos em que o atendimento não pode ser realizado no momento pois os técnicos podem estar todos ocupados, com isso tem a fila de espera que é para onde o funcionário envia o protocolo, a fila tem os protocolos que no momento não estão sendo tratado por nenhum atendente;

A fila nada mais é que uma lista de protocolos ordenados por prioridade, que estão sem atendentes vinculados;

Essa fila ajuda a saber quais os protocolos estão pendentes de atendimento, e dali tirar uma métrica ou estimativa de tempo de atendimento através das observações;

## Anexos

Caso necessário pode anexar qualquer arquivo que tenha no máximo 100mb, na aba de _“Anexos”_ tem o campo _“Descrição do anexo”_ pode ser colocado no campo o nome do arquivo caso queira este campo é obrigatório seu preenchimento;

Para selecionar um arquivo basta clicar no _“clip”_ botão ao lado da _“Descrição do anexo”_, irá abrir o explorador de arquivos do computador, selecione o arquivo e mostrará o arquivo que foi selecionado ao lado do botão com o _“clip”_;

<p align="center">
  <img src="https://github.com/r4f4siqueira/UProtocol/blob/master/docs/images/ImgsManual/Protocolo/ProtocoloAnexo.png?raw=true">
</p>

Também é possível baixar ou remover um anexo na coluna de ações.

## Concluir

Para concluir um protocolo basta ir na tela de detalhes do protocolo e clicar no botão concluir protocolo, ao fazer o isso o protocolo muda para o status de concluído, cria uma observação informando quem foi que concluiu o protocolo e depois de concluído não pode mais ser observado ou alterado;

## Editar Protocolo

Para ativar informações refere ao protocolo basta ir na tela de detalhes do protocolo, mudar as informações que deseja e clicar no botão editar. com isso o protocolo será atualizado;

# Deslogar/Sair

Para sair do UProtocol, basta clicar em sair no canto inferior esquerdo do sistema;
