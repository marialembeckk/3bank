# 3BANK

Plataforma mobile desenvolvida para centralizar a comunicação, a organização das atividades e a gestão financeira do Terceirão do Ensino Médio Integrado do Senac.

## Sobre o Projeto

A organização de um Terceirão envolve arrecadações, eventos, vendas e diversos avisos que frequentemente ficam espalhados em diferentes plataformas. O **3BANK** resolve esse problema reunindo tudo em um único aplicativo, oferecendo mais transparência nas movimentações financeiras e aproximando os estudantes da comissão organizadora.

### Problemas que o 3BANK resolve

* **Falta de transparência:** facilita o acompanhamento dos valores arrecadados e de todas as movimentações do caixa.

* **Informações descentralizadas:** centraliza avisos e comunicados que antes ficavam perdidos em grupos e redes sociais.

* **Dificuldade de organização:** reúne fotos, eventos e registros importantes da turma em um só lugar.

* **Comunicação limitada:** cria um canal mais estruturado entre os estudantes e a comissão.

### Visão de Mercado

Ferramentas como Google Classroom, Microsoft Teams e WhatsApp atendem bem a propósitos específicos, mas não reúnem todos os recursos necessários para a gestão financeira e social de um Terceirão em um só lugar. O 3BANK integra essas necessidades em uma única plataforma.

## Funcionalidades (Requisitos Funcionais)

| Código | Descrição | 
| ----- | ----- | 
| **RF001** | O aplicativo deverá permitir o login e logout de usuários (além de recuperação de senha). | 
| **RF002** | O aplicativo deverá mostrar o tipo de conta (aluno ou comissão), nome e e-mail (somente leitura) e permitir trocar a foto de perfil. | 
| **RF003** | O aplicativo deverá permitir o upload de fotos na galeria para todos os usuários. | 
| **RF004** | O aplicativo deverá permitir a postagem, fixagem e apagamento de anúncios apenas para a comissão. | 
| **RF005** | O aplicativo deverá exibir o saldo atual do caixa da turma a todos os usuários logados. | 
| **RF006** | O aplicativo deverá permitir que apenas a comissão adicione ou retire dinheiro do caixa, com descrição obrigatória (e evento opcional). | 
| **RF007** | O aplicativo deverá permitir o cadastro de usuários como aluno ou como comissão, sendo o cadastro como comissão condicionado a um código. | 
| **RF008** | O aplicativo deverá permitir que apenas o autor ou a comissão possam apagar posts e fotos. | 

## Estrutura de Navegação (Mapa do App)

```
Cadastro ──► Login ◄──► Recuperar Senha
               │
               ▼
             Home
  ┌────┬───────┼───────┬───────┐
  ▼    ▼       ▼       ▼       ▼
Extrato Anúncios Posts Galeria Eventos / Perfil ──► Sair

```

## Tecnologias e Recursos Utilizados

* **Frontend / Mobile:** [Ionic](https://ionicframework.com/) + [Vue.js](https://vuejs.org/)

* **Ambiente Android:** Android Studio

* **Backend / Banco de Dados / Auth:** [Supabase](https://supabase.com/) (PostgreSQL)

* **Prototipação / UI/UX:** Figma

* **Apoio ao Desenvolvimento:** ChatGPT e Claude

## Banco de Dados

O sistema utiliza o **Supabase (PostgreSQL)** com as seguintes tabelas principais:

* **`perfil`**: dados do usuário (`id`, `nome_usuario`, `nome`, `is_admin`, `foto_perfil`, `criado_em`), vinculados a `auth.users.id`.

* **`codigo_comissao`**: validação de códigos ativos para cadastro como comissão (`codigo`, `ativo`, `criado_em`).

* **`caixa`**: saldo atual da turma em centavos (`id`, `saldo_centavos`, `atualizado_em`).

* **`movimentacao`**: registros de entradas e saídas (`id`, `id_admin`, `id_evento`, `tipo`, `valor_centavos`, `descricao`, `saldo_apos_centavos`, `data`).

* **`evento`**: gerenciamento de eventos da turma (`id`, `nome`, `tipo`, `data_evento`, `descricao`, `encerrado`, `criado_em`).

* **`anuncio`**: comunicados da comissão (`id`, `id_usuario`, `id_evento`, `texto`, `fixado`, `origem`, `id_movimentacao`, `data`).

* **`post`**: publicações dos usuários (`id`, `id_usuario`, `id_evento`, `texto`, `data`).

* **`post_imagem`**: imagens associadas aos posts com ordenação (`id`, `id_post`, `caminho`, `ordem`).

* **`galeria`**: fotos das turmas (`id`, `id_usuario`, `id_evento`, `caminho`, `legenda`, `turma`, `ano`, `data`).

* **`curtida`**: interações dos usuários (`id`, `id_usuario`, `alvo_tipo`, `alvo_id`, `data`).

## Como Executar o Projeto

> *Ajuste os comandos abaixo caso o nome dos scripts ou pastas do seu repositório seja diferente.*

```
# 1. Clone o repositório
git clone https://github.com/marialembeckk/3bank.git

# 2. Acesse a pasta do projeto
cd 3bank

# 3. Instale as dependências
npm install

# 4. Configure as variáveis de ambiente do Supabase (.env)
# Adicione a URL e a chave pública (anon key) do seu projeto Supabase

# 5. Inicie o servidor de desenvolvimento
ionic serve

```

## Integrantes

* **Amábile Emanuelly Luz**

* **Elisa Rossetti**

* **Isabella Daberkow**

* **Karina Meier**

* **Maria Eduarda Lembeck**

Desenvolvido no **Ensino Médio Integrado do Senac** como projeto prático de gestão, colaboração e transparência financeira estudantil.
