## RF001 - Cadastro de Usuários

**Como** um usuário não registrado,<br>
**Eu quero** cadastrar uma conta,<br>
**Para que** eu possa acessar o sistema e utilizar suas funcionalidades.<br>

**Dado que** estou na página de cadastro,<br>
**Quando** eu preencher os campos Nome, CPF, e-mail, gênero, data de nascimento e endereço,<br>
**Então** minha conta será criada e eu poderei acessar o sistema.<br>

## RF002 - Anúncio de Ingressos

**Como** um usuário certificado,<br>
**Eu quero** anunciar ingressos no marketplace,<br>
**Para que** eu possa vender meus ingressos.<br>

**Dado que** estou logado como um usuário certificado,<br>
**Quando** eu preencher os detalhes do ingressos com nome do evento, data, horário e local,<br>
**Então** os ingressos serão anunciados no marketplace e estarão disponíveis para venda.<br>


## RF003 - Compra e Pagamento de Ingressos por Usuários

**Como** um usuário comum,<br>
**Eu quero** realizar a compra e pagamento de um ingresso no marketplace,<br>
**Para que** eu possa participar de eventos.<br>

**Dado que** estou navegando no marketplace,<br>
**Quando** eu selecionar um ingresso de algum evento e seguir o processo de compra,<br>
**Então** eu poderei realizar o pagamento e concluir a compra do ingresso.<br>


## RF004 Emissão Virtual de Ingressos

**Como** um usuário que comprou um ingresso,<br>
**Eu quero** receber meu ingresso de forma virtual,<br>
**Para que** eu possa acessá-lo rapidamente sem esperar pela entrega física.<br>

**Dado que** minha compra foi aprovada,<br>
**Quando** a transação for concluída,<br>
**Então** eu receberei meu ingresso virtual por e-mail, reduzindo custos de fabricação e acelerando a entrega.<br>

## RF005 Gerenciamento de Controle de Inggressos

**Como** um usuário certificado que possui eventos no sistema,<br>
**Eu quero** gerenciar o controle de ingressos,<br>
**Para que** eu possa monitorar, editar e administrar o estoque de ingressos disponíveis e vendidos.<br>

**Dado que** estou logado como usuário certificado,<br>
**Quando** eu acessar algum evento,<br>
**Então** poderei visualizar os dados de cada ingresso e do evento vinculado.<br>

## RF006 Autenticação de Ingressos Via Aplicativo

**Como** um usuário privilegiado,<br>
**Eu quero** autenticar ingressos utilizando um aplicativo,<br>
**Para que** eu possa validar a entrada dos participantes de forma eficiente e segura.<br>

**Dado que** estou logado como um usuário privilegiado no aplicativo,<br>
**Quando** escanear o QR code de um ingresso,<br>
**Então** o ingresso será autenticado, e eu verei uma confirmação de sua validade.<br>
