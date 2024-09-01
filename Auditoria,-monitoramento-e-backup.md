# Auditoria, Monitoramento e Backup

## Auditoria e monitoramento com Django Simple History

A funcionalidade de auditoria foi implementada no sistema utilizando a biblioteca Django Simple History. Essa implementação visa garantir a rastreabilidade e o histórico completo das operações realizadas nos modelos de dados relevantes. A seguir, estão os detalhes sobre como a auditoria foi configurada e como os administradores podem utilizar essa funcionalidade.

### Implementação

1. **Biblioteca Django Simple History:**
   Utilizamos a biblioteca [Django Simple History](https://django-simple-history.readthedocs.io/en/latest/) para registrar alterações em nossos modelos de dados. Essa biblioteca fornece um meio simples e eficiente para rastrear mudanças feitas em instâncias de modelos ao longo do tempo.

2. **Modelos Configurados:**
   A configuração foi realizada para registrar a criação, atualização e exclusão de registros dos seguintes modelos:
   - **Modelo de Compras:** Toda alteração no modelo de compras será registrada, incluindo a criação, atualização e exclusão.
   - **Modelo de Usuário:** Mudanças no modelo de usuário, como atualizações de perfil e alterações de dados, também serão registradas.   

3. **Armazenamento dos Registros:**
   Os registros de auditoria são armazenados na mesma base de dados que os dados principais. Cada modelo configurado com Django Simple History terá uma tabela de histórico associada, permitindo a visualização e recuperação de alterações passadas.

4. **Acesso aos Registros:**
   Os registros de auditoria serão exibidos para o usuário na aplicação front-end.


## Backup

Para realizar backups do banco de dados, implementamos um comando customizado em Django: python manage.py backupdb. Este comando está localizado em apps/core/management/commands/backup.py.

O comando realiza o backup do banco de dados PostgreSQL e salva o arquivo de backup em um diretório específico: apps/core/backups. Além disso, o processo de backup está integrado ao nosso pipeline de CI/CD, garantindo que um backup seja gerado automaticamente sempre que novas migrações forem aplicadas ao banco de dados. Isso assegura que você tenha sempre uma cópia recente e consistente dos dados, minimizando o risco de perda de informações.


