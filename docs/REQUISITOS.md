# Requisitos – Sistema de Auditoria Hospitalar Particular (Tema NN)

## 1. Objetivo

Desenvolver um sistema web para divulgação, solicitação e gerenciamento de serviços de auditoria hospitalar particular.

## 2. Atores

- Cliente
- Administrador
- Auditor Hospitalar

## 3. Requisitos Funcionais

- **RF01:** Cadastrar clientes.
- **RF02:** Realizar login de clientes e administradores.
- **RF03:** Exibir os serviços de auditoria.
- **RF04:** Permitir solicitação de auditoria.
- **RF05:** Gerenciar solicitações e alterar status.
- **RF06:** Enviar notificação para um canal do Discord ao criar uma solicitação.
- **RF07:** Consultar a API ViaCEP para preencher o endereço automaticamente.
- **RF08:** Registrar solicitações e notificações no banco de dados.

## 4. Requisitos Não Funcionais

- **RNF01:** API desenvolvida em Node.js.
- **RNF02:** Banco PostgreSQL.
- **RNF03:** Aplicação executada com Docker Compose.
- **RNF04:** Uso de variáveis de ambiente para credenciais.

## 5. Mensagens do Sistema

| Evento | Destinatário | Conteúdo |
|--------|--------------|----------|
| Nova solicitação | Discord | Aviso de nova auditoria solicitada. |
| Solicitação criada | Cliente | Confirmação do cadastro. |
| Status atualizado | Cliente | Informação sobre o andamento da auditoria. |

## 6. Entidades do Banco

- Cliente
- Administrador
- Serviço
- Solicitação_Auditoria
- Histórico_Status
- Notificação

## 7. Fora do Escopo

- Pagamentos online.
- Aplicativo mobile.
- Integração com prontuários hospitalares.
- Emissão de nota fiscal.
- Inteligência Artificial para análise de documentos.