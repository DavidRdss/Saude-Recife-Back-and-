# Entrega individual AVA2 — Saúde Recife (Django)

Esta pasta contém a implementação em Django preparada para a atividade individual. O backend original em JavaScript foi mantido intacto; esta entrega está isolada aqui para não misturar as duas tecnologias.

## Arquivo do projeto
Baixe e extraia **Saude_Recife_Django_Fonte.zip**. O pacote contém o projeto Django, templates HTML, CSS, modelos, views, rotas, migração inicial, dados demonstrativos, testes e README.

## Executar no Windows
1. Instale Python 3.10 ou superior.
2. Abra o terminal dentro da pasta extraída.
3. Execute:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_demo_data
.\.venv\Scripts\python.exe manage.py runserver
```

4. Abra http://127.0.0.1:8000/ no navegador.

## Funcionalidades
- Avaliação com seleção múltipla de sintomas e validação.
- Orientação educativa sobre possível especialidade para procurar.
- Sinais de alerta com orientação para atendimento de emergência e SAMU 192.
- Resumo da avaliação e histórico por sessão.
- Persistência SQLite, modelos Django e painel administrativo.
- Ajuste de fonte e leitura em voz alta compatível com o navegador.

## Limites importantes
O sistema é acadêmico e demonstrativo: não diagnostica, não substitui um profissional e não utiliza protocolo clínico validado. Não deve ser usado para decisões reais de saúde. O histórico contém dados sensíveis de sintomas; a versão demonstração reduz os identificadores coletados.

A interface é uma implementação funcional própria. O acesso de inspeção ao protótipo Figma não foi concedido à integração, então a fidelidade visual aos protótipos ainda precisa ser conferida manualmente.

A pasta inclui apenas a implementação Django da AVA2 e não modifica os arquivos de backend JavaScript existentes no repositório.
