# Dropbase · Backend

Estrutura inicial do backend do Dropbase em ASP.NET Core (.NET 10). O projeto registra um contexto do Entity Framework Core para PostgreSQL com Npgsql.

## Estado atual

`Program.cs` configura o serviço e `DbContext.cs` define o contexto do banco. O clone público depende da configuração local `StringConect.StringConect.KeyBank`, usada para obter a conexão. Mantenha as credenciais fora do Git. Esta versão ainda não define rotas para o frontend.

## Projeto relacionado

[Interface do Dropbase](https://github.com/adrian-ariel/Dropbase)
