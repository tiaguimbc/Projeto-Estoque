# 📦 Controle de Estoque - SCM

Sistema avançado de gestão de inventário e controle de suprimentos (Supply Chain Management). Esta aplicação foi desenvolvida para oferecer controle total sobre o ciclo de vida de materiais, desde a entrada até a classificação de qualidade e armazenamento de ativos.



## 🚀 Funcionalidades Principais
* **Gestão de Ativos em Nuvem:** Integração total com **Firebase Firestore** para sincronização de dados em tempo real.
* **Controle de Mídia:** Upload e visualização de fotos dos materiais utilizando **Firebase Storage**.
* **Classificação Estratégica:** Organização de itens por categorias (A, B, C, D) e tipos de materiais.
* **Dashboard Operacional:** Visualização rápida de métricas, incluindo total de itens e status de estoque (Pronto, Remanufaturado, Retorno, Danificado).
* **Filtros Inteligentes:** Pesquisa dinâmica por nome e filtragem por categoria para localização rápida de insumos.
* **Sistema de Notificações:** Feedback instantâneo ao usuário via Toast notifications para ações de cadastro, edição e exclusão.

## 🛠️ Stack Tecnológica
* **Frontend:** HTML5 e Tailwind CSS (Design responsivo e focado em UX).
* **Core:** JavaScript (ES6+).
* **Backend as a Service (BaaS):** Firebase (Firestore Database & Cloud Storage).
* **Ícones:** Lucide Icons.

## 🧩 Diferenciais de Implementação
* **Gestão de Estados de Estoque:** O sistema não apenas conta itens, mas segmenta a disponibilidade (ex: estoque de terceiros vs. danificados), permitindo uma visão fiel do inventário disponível para uso.
* **Arquitetura CRUD Completa:** Implementação robusta de Create, Read, Update e Delete diretamente integrada à nuvem.
* **Design Minimalista:** Sidebar de navegação intuitiva e modais de cadastro que facilitam a operação diária no galpão ou escritório.

## 📋 Como rodar o projeto
1.  Clone este repositório.
2.  Substitua as constantes de configuração do Firebase (`firebaseConfig`) no arquivo `index.html` pelas suas chaves do projeto.
3.  Abra o arquivo via Live Server ou hospede em serviços como Vercel/GitHub Pages.
