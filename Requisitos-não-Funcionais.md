## RNF001 - Autenticação do Cliente

**Como** um usuário,<br>
**Eu quero** realizar login no sistema,<br>
**Para que** eu possa acessar minhas funcionalidades personalizadas.<br>

**Dado que** estou na página de login,<br>
**Quando** inserir minhas credenciais de usuário,<br>
**Então** o sistema autenticará minhas informações para permitir o acesso.<br>

## RNF002 - Disponibilidade Contínua do Marketplace

**Como** um usuário do marketplace,<br>
**Eu quero** acessar o marketplace a qualquer hora do dia ou da noite,<br>
**Para que** eu possa comprar ingressos quando for conveniente para mim.<br>

**Dado que** que estou buscando por ingressos no sistema,<br>
**Quando** acessa o site,<br>
**Então** o marketplace estará disponível 24 horas por dia, todos os dias da semana<br>

## RNF003 - Restrição de Acesso ao Histórico de Compras

**Como** um usuário do sistema,<br>
**Eu quero** acessar meu próprio histórico de compras,<br>
**Para que** minhas informações pessoais e de compras sejam protegidas.<br>

**Dado que** que estou autenticado no sistema,<br>
**Quando** acessar meu histórico de compras,<br>
**Então** apenas as informações das minhas compras serão exibidas, garantindo privacidade e segurança.<br>

## RNF004 - Plataforma Web

**Como** um usuário,<br>
**Eu quero** acessar o sistema através de um website,<br>
**Para que** eu possa navegar e utilizar todas as funcionalidades oferecidas.<br>

**Dado que** estou buscando por ingressos,<br>
**Quando** navegar pelo website do sistema,<br>
**Então** poderei utilizar todas as funcionalidades disponíveis no sistema.<br>

## RNF005 - Logs de Auditoria com Django Simple History

**Descrição:** Implementar logs de auditoria para operações de banco de dados relevantes utilizando a biblioteca Django Simple History. Esses logs registrarão e armazenarão detalhes das alterações feitas nos modelos de dados do sistema, garantindo rastreabilidade e histórico completo das operações realizadas.

**Detalhes de Implementação:**
- Utilização da biblioteca Django Simple History para registrar alterações nos modelos de dados.
- Configuração para registrar criação, atualização e exclusão de registros dos modelos de compras e pagamentos.
- Armazenamento dos registros de auditoria na mesma base de dados.
