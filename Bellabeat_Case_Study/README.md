# 🏆 Case Study: Estratégia de Crescimento da Bellabeat

## 💡 Pergunta de Negócio
Quais são as tendências de uso de dispositivos inteligentes que podem orientar a estratégia de marketing da Bellabeat?

## 🛠️ Ferramentas Utilizadas
* **Processamento e Limpeza:** SQL (SQLite / DB Browser)
* **Visualização:** [Excel/Google Sheets]
* **Documentação:** [PDF/Adobe Acrobat]

## 📋 Resumo da Metodologia
1.  **Ask:** Definir a pergunta de negócio da Bellabeat.
2.  **Prepare/Process:** Limpeza de dados CSV (correção de formato de data AAAA-MM-DD), inspeção de esquema PRAGMA. O **INNER JOIN** de Atividade e Sono falhou devido a incompatibilidade de dados, limitando a análise aos dados de **Atividade Diária**.
3.  **Analyze:** Análise exploratória de dados (AED) via consultas SQL para identificar o perfil do usuário e tendências semanais.
4.  **Share/Act:** Criação de visualizações e elaboração de três recomendações de negócio.

## 📊 Principais Descobertas e Visualizações

### 1. Alto Nível de Sedentarismo
O usuário médio é **Moderadamente Ativo** (7.638 passos), mas passa 15,5 horas por dia em estado sedentário.

![Gráfico de Foco no Sedentarismo](visualizacoes/Foco_no_Sedentarismo.png)

### 2. Risco de Abandono Semanal
O engajamento cai drasticamente no **Domingo**, dia com a menor média de passos (7.161).

![Gráfico de Foco nos Passos](visualizacoes/Foco_nos_Passos.png)

## ✅ Recomendações de Negócio (ACT)
1.  **Combater Sedentarismo:** Implementar alertas de movimento no app.
2.  **Incentivo no Fim de Semana:** Criar desafios gamificados para o Domingo.
3.  **Foco em Metas:** Estruturar o marketing para motivar o usuário a atingir consistentemente 10.000 passos.