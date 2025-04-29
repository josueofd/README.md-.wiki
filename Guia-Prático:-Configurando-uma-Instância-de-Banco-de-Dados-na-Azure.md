Welcome to the README.md- wiki!
# Guia Prático: Configuração de Instância Gerenciada de SQL no Azure

## Visão Geral
Este guia detalha o processo de configuração de uma Instância Gerenciada de SQL no Azure, com dicas e boas práticas para documentar e compartilhar sua experiência no GitHub.

## Pré-requisitos
- **Conta Azure ativa**: Uma assinatura válida do Azure.
- **Permissões adequadas**: Papel de Contribuidor no grupo de recursos.

## Passo a Passo

### 1. Criação da Instância Gerenciada
1. Acesse o [Portal do Azure](https://portal.azure.com) e selecione **"SQL do Azure"** no menu lateral.
2. Clique em **+ Criar** e escolha **"Instância Gerenciada de SQL"**.
3. Preencha os campos obrigatórios na guia **Básico**:
   - Assinatura e grupo de recursos.
   - Nome da instância (obedeça às regras de nomenclatura).
   - Região desejada.
   - Método de autenticação (recomenda-se autenticação SQL).
   - Nome de usuário e senha do administrador (senha forte, com no mínimo 16 caracteres).
4. Configure as opções avançadas de rede e segurança, conforme necessário.
5. Clique em **Criar** para provisionar a instância.

### 2. Criação de Banco de Dados
1. Após a instância estar provisionada, acesse-a no portal.
2. Na página **"Visão geral"**, clique em **+ Novo banco de dados**.
3. Defina o nome e as configurações básicas do banco de dados.
4. Escolha a fonte de dados (banco vazio ou restauração de backup).
5. Revise os detalhes e clique em **Criar**.

### 3. Recuperação de Detalhes de Conexão
1. Na guia **"Visão Geral"** da instância, copie o **FQDN** (nome do host completo).
2. Use o FQDN em ferramentas de conexão ou scripts para acessar o banco de dados.

## Gerenciamento de Usuários e Permissões
- **Usuário Administrador**: Criado durante a implantação, com permissões totais.
- **Usuários Adicionais**: Podem ser criados e gerenciados posteriormente, com permissões atribuídas conforme a necessidade.

## Dicas e Observações
- Tempos de provisionamento podem variar, especialmente na primeira instância da sub-rede.
- O nome do administrador **não pode ser alterado** após a criação.
- A senha do administrador pode ser redefinida pelo portal.

## Estrutura do Repositório
- **README.md**: Documentação principal com instruções detalhadas.
- **/images**: Capturas de tela relevantes para cada etapa.
- **/resources**: Links úteis e arquivos adicionais.

## Recursos Úteis
- [Documentação oficial da Azure SQL](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-create-quickstart?view=azuresql&tabs=azure-portal)

## Como Contribuir
Sinta-se à vontade para abrir issues ou pull requests para melhorias neste guia.

## Licença
Este projeto está licenciado sob a [Licença MIT](LICENSE).