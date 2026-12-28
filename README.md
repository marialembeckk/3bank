# 3BANK

Plataforma mobile desenvolvida para centralizar a comunicação, a organização das atividades e a gestão financeira do Terceirão do Ensino Médio Integrado do Senac.

---

## Sobre o Projeto

A organização de um Terceirão envolve arrecadações, eventos, vendas e diversos avisos que frequentemente ficam espalhados em diferentes plataformas. O **3BANK** resolve esse problema reunindo tudo em um único aplicativo, oferecendo mais transparência nas movimentações financeiras e aproximando os estudantes da comissão organizadora.

### Problemas que o 3BANK resolve
- **Falta de transparência:** facilita o acompanhamento dos valores arrecadados e de todas as movimentações do caixa.
- **Informações descentralizadas:** centraliza avisos e comunicados que antes ficavam perdidos em grupos e redes sociais.
- **Dificuldade de organização:** reúne fotos, eventos e registros importantes da turma em um só lugar.
- **Comunicação limitada:** cria um canal mais estruturado entre os estudantes e a comissão.

---

## Funcionalidades (Requisitos Funcionais)

- **Autenticação (`RF001`, `RF007`):** login, logout e recuperação de senha, com cadastro diferenciado para **Aluno** e **Comissão** (mediante código de validação).
- **Perfil de Usuário (`RF002`):** exibição do tipo de conta, nome e e-mail (somente leitura) e opção de alterar a foto de perfil.
- **Galeria de Turmas (`RF003`):** upload de fotos na galeria disponível para todos os usuários.
- **Quadro de Anúncios (`RF004`):** postagem, fixagem e exclusão de anúncios restritas à comissão.
- **Gestão Financeira e Extrato (`RF005`, `RF006`):** exibição do saldo atual do caixa para todos os usuários logados. Apenas a comissão pode adicionar ou retirar valores, com descrição obrigatória e vínculo opcional a um evento.

---

## Estrutura de Navegação

```text
Cadastro ──► Login ◄──► Recuperar Senha
               │
               ▼
             Home
  ┌────┬───────┼───────┬───────┐
  ▼    ▼       ▼       ▼       ▼
Extrato Anúncios Posts Galeria Eventos / Perfil ──► Sair
