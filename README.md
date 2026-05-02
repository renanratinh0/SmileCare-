# 🦷 SmileCare - Gestão Odontológica Inteligente

![GitHub repo size](https://img.shields.io/github/repo-size/renanratinh0/smilecare?style=for-the-badge)
![GitHub language count](https://img.shields.io/github/languages/count/renanratinh0/smilecare?style=for-the-badge)
![GitHub last commit](https://img.shields.io/github/last-commit/renanratinh0/smilecare?style=for-the-badge)
![License](https://img.shields.io/badge/license-Unlicense-blue?style=for-the-badge)

O **SmileCare** é uma plataforma completa de gerenciamento odontológico desenvolvida para otimizar o dia a dia de clínicas e consultórios. O sistema integra o controle de pacientes, agendamentos, prontuários eletrônicos, finanças e relatórios em um único ambiente, garantindo organização, eficiência e a melhor experiência para profissionais e pacientes.
![Screenshot do SmileCare](img.png)
---

## 📋 Pré-requisitos

Para rodar o projeto localmente ou contribuir, você precisará de:

* Um navegador web moderno (Chrome, Firefox, Edge ou Safari).
* Conexão estável com a internet (para carregamento de bibliotecas via CDN).
* Um editor de código (recomendamos o [VS Code](https://code.visualstudio.com/)).
* Extensão **Live Server** para o VS Code (essencial para o funcionamento dos módulos JavaScript e Firebase).

---

## 🚀 Instalação e Execução

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/renanratinh0/smilecare.git
   ```

2. **Navegue até a pasta do projeto:**
   ```bash
   cd smilecare
   ```

3. **Configuração do Backend (Firebase):**
   O sistema utiliza o Firebase para autenticação e banco de dados. Caso deseje utilizar sua própria instância, atualize as credenciais no arquivo `firebase-config.js`:
   ```javascript
   export const firebaseConfig = {
       apiKey: "SUA_API_KEY",
       authDomain: "seu-projeto.firebaseapp.com",
       projectId: "seu-projeto",
       // ...outros campos
   };
   ```

4. **Execução:**
   Abra o arquivo `index.html` utilizando o **Live Server** para evitar erros de política de origem (CORS) e garantir o carregamento dos módulos.

---

## 📂 Estrutura do Projeto

O sistema é modular, facilitando a manutenção e expansão de funcionalidades:

```text
├── agendamento/
│   └── Agendamento.html        # Gestão de novos horários e lista de consultas
├── anamnese/
│   └── anamnese.html           # Prontuário eletrônico, receitas e atestados
├── consultas/
│   └── consultas.html          # Visão da agenda diária operacional
├── Estoque/
│   └── estoque.html            # Gestão de insumos, SKUs e validades
├── Finaceiro/
│   └── financeiro.html         # Painel de faturamento e fluxo de caixa
├── modulos/
│   └── admin/
│       └── usuarios.html       # Gerenciamento de usuários e permissões
├── pacientes/
│   └── CastradoClientes.html   # Cadastro e CRM de pacientes
├── firebase-config.js          # Configuração centralizada do Firebase
├── index.html                  # Landing Page institucional
├── login.html                  # Interface de autenticação
├── painel.html                 # Dashboard administrativo principal
└── LICENSE                     # Licença de código aberto (Unlicense)
```

---

## 💻 Tecnologias Utilizadas

* **CSS Framework:** [Tailwind CSS](https://tailwindcss.com/) para design responsivo.
* **Backend as a Service:** [Firebase](https://firebase.google.com/) (Firestore NoSQL e Authentication).
* **Charts:** [Chart.js](https://www.chartjs.org/) para relatórios financeiros dinâmicos.
* **Icons:** [Font Awesome 6](https://fontawesome.com/).
* **Typography:** [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.

---

## ✨ Funcionalidades Principais

* **🖥️ Dashboard Geral:** Acompanhamento de KPIs como clientes ativos, consultas do dia e receita mensal.
* **🦷 Prontuário Digital:** Sistema completo de anamnese, histórico de atendimentos e evolução clínica.
* **📜 Documentação Clínica:** Geração automática de receituários odontológicos e atestados com CID-10.
* **📦 Gestão de Estoque:** Monitoramento de estoque baixo, controle de SKUs e alertas de itens vencidos.
* **📈 Inteligência Financeira:** Gráficos de receita por procedimento, faturamento por dentista e balanço anual.
* **📅 Agenda Integrada:** Fluxo simplificado que permite abrir o prontuário diretamente do agendamento.

---

## 🤝 Como Contribuir

1. Faça um **Fork** do projeto.
2. Crie uma **Branch** para sua funcionalidade (`git checkout -b feature/NovaFuncionalidade`).
3. Realize o **Commit** das suas alterações (`git commit -m 'Add: Descrição da funcionalidade'`).
4. Envie para o repositório remoto (`git push origin feature/NovaFuncionalidade`).
5. Abra um **Pull Request**.

---

## 📝 Licença

Este projeto é um software livre lançado sob a licença **Unlicense**. Você é livre para copiar, modificar e distribuir conforme necessário. Para mais detalhes, consulte o arquivo [LICENSE](LICENSE).

---
Desenvolvido por [Renan Ratinho](https://github.com/renanratinh0).
