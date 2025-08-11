# Distribuidora API

API backend para o sistema de CRUD de produtos da Distribuidora.

## 🚀 Tecnologias utilizadas

- .NET 8  
- C#  
- Entity Framework Core  
- SQL Server (container Docker para desenvolvimento local)  
- Azure (banco de dados hospedado na nuvem)  
- Docker  

## 📋 Funcionalidades

- Cadastro de produtos  
- Listagem de produtos  
- Atualização de produtos  
- Exclusão de produtos  

## 💻 Como rodar localmente

### Pré-requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download) instalado  
- Docker instalado para rodar o SQL Server em container  

### Passos para rodar

1. Clone o repositório:  
   ```bash
   git clone https://github.com/alvesalejr/distribuidora-api.git
2. Entre na pasta do projeto:
```bash
   cd distribuidora-api
```
3.Inicie o container Docker do SQL Server (se já estiver criado):
```bash
   docker start sqlserver-distribuidora
```

4. Configure a string de conexão no appsettings.json ou variáveis de ambiente para apontar para seu banco SQL Server local (via container) ou para o banco hospedado no Azure.

5. Rode as migrations para criar as tabelas (caso necessário):
```bash
   dotnet ef database update
```

6. Execute a API:
```bash
   dotnet run
```
A API estará rodando por padrão em https://localhost:5001 (ou conforme configurado).

🧪 Testes
Para testar a API, você pode usar o Swagger que já está configurado.
Acesse a interface Swagger via navegador na URL da API (exemplo):
```bash
   [dotnet run](https://localhost:5001/swagger)
```

☁️ Implantação no Azure
Se você implantou a API no Azure:

Configure as variáveis de ambiente com a string de conexão correta para o banco de dados na nuvem.

Certifique-se que as configurações de rede e segurança permitem o acesso da API ao banco.

🔗 Links úteis
Frontend: distribuidora-app
Projeto vitrine: distribuidora
