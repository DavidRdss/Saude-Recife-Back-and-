# Relatório individual — AVA2
## Projeto: Saúde Recife
**Aluno:** David Rafael da Silva Santos  
**Instituição:** Faculdade Senac  
**Tecnologia:** Python e Django  
**Tela desenvolvida:** Avaliação de sintomas e orientação de especialidade médica

### Objetivo
A tela permite que a pessoa selecione sintomas apresentados e receba uma orientação educativa sobre qual especialidade ou tipo de atendimento pode procurar. A ferramenta não realiza diagnóstico e não substitui avaliação profissional.

### Implementação
A solução foi desenvolvida com Django, separando rotas, views, modelos e templates. As respostas da avaliação são gravadas no banco SQLite. O fluxo inclui seleção múltipla de sintomas, validação do formulário, resultado com resumo, histórico por sessão e recursos básicos de acessibilidade.

### Banco de dados
Foram criados modelos para sintomas, especialidades e avaliações, com migração inicial e comando para inserir dados demonstrativos.

### Segurança e limites
O projeto é demonstrativo e não utiliza protocolo clínico validado. Sinais de alerta recebem destaque para procurar atendimento de emergência. O histórico é associado à sessão, sem exigir nome ou CPF.

### Observação sobre os protótipos
A integração não conseguiu acessar os arquivos do Figma para inspecionar os elementos visuais. Portanto, esta entrega apresenta uma implementação funcional própria do Saúde Recife, cuja fidelidade visual deve ser comparada aos protótipos originais.

### Evidências
Inserir capturas reais da tela de avaliação, resultado e histórico após executar o projeto localmente. As capturas devem corresponder ao sistema efetivamente executado.

### Como executar
Consulte o arquivo `README.md` nesta pasta e siga os comandos para Windows. O código-fonte está no arquivo compactado `Saude_Recife_Django_Fonte.zip`.
