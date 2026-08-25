#  CRM Imobiliário - Salesforce Dev & Admin Portfolio

##  Sobre o Projeto
Solução ponta a ponta desenvolvida na plataforma Salesforce para gestão de imóveis, agendamento de visitas e métricas de vendas. Combina arquitetura declarativa (No-Code), regras de negócio avançadas em código Apex e um **Lightning Custom App** dedicado.

---

##  Aplicativo Lightning Personalizado (Custom App)
Foi criado o aplicativo **Gestão Imobiliária** para centralizar a experiência do usuário com navegação simplificada entre imóveis, visitas, clientes e indicadores.

![Custom App Navigation](images/custom-app.png)

---

##  Modelagem de Dados
Uso de objetos customizados com relacionamentos Master-Detail e Lookup para vincular clientes, imóveis e histórico de visitas.

![Modelo de Dados](images/schema-builder.png)

---

##  Automação Declarativa & Regras de Negócio
* **Validation Rule:** Garante preenchimento de valor para imóveis vendidos.
* **Record-Triggered Flow:** Ao marcar um imóvel como "Vendido", cancela automaticamente todas as visitas pendentes associadas.

![Flow de Vendas](images/flow-autocompleta.png)

---

##  Desenvolvimento Programático (Apex)
* **Apex Trigger (`VisitaTrigger`):** Validação no servidor que impede agendamentos simultâneos para o mesmo imóvel.
* **Test Class (`VisitaTriggerTest`):** Teste unitário cobrindo os cenários com sucesso e de erro.

![Erro de Validação](images/trigger-error.png)
![Cobertura de Teste Apex](images/code-coverage.png)

---

##  Dashboards e Relatórios
Visão em tempo real sobre imóveis por status, faturamento potencial e volume de visitas.

![Dashboard Gerencial](images/dashboard.png)

---

##  Tecnologias Utilizadas
* Salesforce Developer Edition Org (Lightning Experience)
* Apex (Triggers e Unit Tests)
* Salesforce Flow & Validation Rules
* Custom App & Dashboards
* VS Code & Salesforce CLI (SFDX)"# Projeto-Salesforce-Imobiliaria-validacao-flows-dashboard" 
