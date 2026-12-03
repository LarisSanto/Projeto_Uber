

# Projeto de Análise de Dados da Uber 🚖📊  
Este projeto tem como objetivo analisar um conjunto de dados da **Uber (Kaggle, 2024)** com **150.000 registros**, utilizando **SQL Server** para explorar padrões de corridas, cancelamentos, formas de pagamento e satisfação de clientes/motoristas.


**Sobre o Dataset** 

- Fonte: [Kaggle - Uber Ride Analytics Dashboard](https://www.kaggle.com/)  
- Registros: 150.000  
- Principais colunas:  
  - `Date`, `Time` → Data e hora da corrida  
  - `Booking_Status` → Status da reserva (Completed, Cancelled, Incomplete, etc.)  
  - `Vehicle_Type` → Tipo de veículo utilizado  
  - `Pickup_Location`, `Drop_Location` → Origem e destino  
  - `Booking_Value` → Valor da corrida  
  - `Ride_Distance` → Distância percorrida  
  - `Payment_Method` → Método de pagamento  
  - `Driver_Ratings`, `Customer_Rating` → Avaliações  


**Estrutura do Projeto**  

- Criação do Banco de Dados
  - CREATE DATABASE Projeto_Uber;
  - USE Projeto_Uber;

- Importação do Dataset
  - Arquivo .csv
  - Importado via SQL Server Import Wizard.

- Tabela Criada
  - Tabela principal: uber_database

- Criação de Dashboard
  - Importado e criado via Power BI.


**Conclusões**

- UPI é o método de pagamento preferido.
- A maioria das corridas foi concluída, mas há registros relevantes de cancelamentos e incompletas.
- Cancelamentos de motoristas ocorrem principalmente por problemas no veículo.
- Clientes tendem a avaliar motoristas melhor do que motoristas avaliam clientes.

**Tecnologias Utilizadas**

- SQL Server Management Studio (SSMS)
- Kaggle (dataset)
- Tableau (dashboard)
- GitHub (documentação e versionamento)


**Dashboard(Tableau)**

<img width="1100" height="800" alt="image" src="https://github.com/user-attachments/assets/5ba2ca12-c07c-43ae-b375-074a102829cf" />



### 👩🏽 Sobre Mim

Sou **Larissa dos Santos Silva**, descbrindo a area de dados. Aqui compartilho os principais projetos que desenvolvi durante minha formação na Área de Dados.


Este projeto faz parte do meu processo de aprendizado e desenvolvimento pessoal e profissional. 


Estou super aberta para sugestôes e dicas!



### 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil%20Profissional-blue?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/seu-perfil)  
www.linkedin.com/in/laris-santos

https://unique-onion-409.notion.site/Ol-meu-nome-Larissa-dos-Santos-1ffae8705fee800499d2fd44643ebcf5?source=copy_link

✉️ larissa.santos.silva9902@gmail.com

---

<p align="center">Feito com 🖤 por Larissa dos Santos Silva</p>
