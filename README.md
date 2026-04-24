# COP30 - Sistema de Gestão de Passagens de Ônibus

Este projeto é uma aplicação web voltada para a gestão de viagens, assentos e vendas de passagens. O sistema permite desde a visualização interativa do mapa de assentos de um ônibus até o controle administrativo de pagamentos e usuários.

## 🚀 Funcionalidades

### Clientes e Vendas
- **Seleção de Assentos:** Interface visual interativa para escolha de lugares em diferentes ônibus.
- **Integração ViaCEP:** Preenchimento automático de endereço ao informar o CEP no formulário de compra.
- **Cadastro de Usuários:** Fluxos de cadastro para clientes e administradores.

### Administrativo
- **Gestão de Assentos:** Atualização de status (disponível/ocupado) e remoção em massa de assentos por placa de ônibus.
- **Painel de Pagamentos:** Tabela dinâmica com filtros de busca, ordenação e modal de edição para gerenciar o status das compras (Pendente, Pago, Cancelado).
- **Vínculo de Coordenadores:** Identificação automática do coordenador responsável por cada veículo.

## 🛠️ Tecnologias Utilizadas

- **Front-end:** HTML5, CSS3, JavaScript (ES6+).
- **Integrações:** Fetch API para consumo de serviços REST e API ViaCEP.
- **Back-end (Referência):** API REST rodando em `http://localhost:8080` (endpoints: `/assentos`, `/compras`, `/Usuario`, `/coordenadores`).

## 📂 Estrutura de Arquivos JS

- `assentospreen.js`: Lógica principal da renderização do mapa de assentos (4 colunas).
- `pagamentosmod.js`: Gerenciamento da tabela de pagamentos, incluindo edição via modal e filtros.
- `viacep.js`: Script de integração com o webservice de CEP.
- `buscarCoordenador.js`: Busca e exibe informações do coordenador do ônibus selecionado.
- `assentoadmexclui.js`: Funcionalidade de exclusão administrativa de assentos.

## 🔧 Como Executar

1. **Pré-requisitos:**
   - É necessário que o backend da aplicação esteja rodando em `http://localhost:8080`.
   
2. **Configuração do Front-end:**
   - Certifique-se de que os arquivos estáticos estejam dentro da estrutura de pastas do seu servidor (ex: `src/main/resources/static`).
   - Abra o arquivo principal (geralmente `index.html` ou `login.html`) em seu navegador.

3. **Endpoints Utilizados:**
   - `GET /assentos`: Lista todos os assentos.
   - `PUT /assento/{id}`: Atualiza status de um assento específico.
   - `DELETE /assentos/excluir?placa={placa}`: Remove assentos de um ônibus.
   - `POST /Usuario`: Cadastra novos usuários.
   - `GET /compras`: Lista o histórico de vendas.

## 🎨 Interface

O sistema conta com um layout responsivo e estilizado:
- Cores indicativas: Verde (Disponível), Vermelho (Ocupado/Vendido).
- Elementos visuais como volante e escadas para simular o ambiente real do ônibus.

---
*Projeto desenvolvido para facilitar a logística de transporte em eventos e viagens em grupo.*