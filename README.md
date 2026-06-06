# Santander Dev Week 2023 - ETL com Python

## Visão Geral
Este projeto contém um notebook Python de demonstração para um fluxo ETL simples aplicado a um cenário de marketing personalizado no Santander.

O objetivo é:
- Extrair dados de uma planilha CSV ('SDW2023.csv')
- Transformar os dados gerando mensagens personalizadas de marketing usando IA Generativa (Gemini 2.5 Flash)
- Carregar o resultado em um arquivo JSON atualizado ('SDW2023_atualizado.json')

## Arquivos Principais
- SantanderDevWeek2023.ipynb: notebook com a implementação das etapas ETL.
- SDW2023.csv: arquivo de entrada com a lista de clientes.
- 'SDW2023_atualizado.json': arquivo de saída gerado pelo notebook.

## Estrutura do Notebook
1. **Extract**
   - Leitura do CSV usando a biblioteca Pandas
   - Conversão para lista de dicionários
   - Inicialização de um campo 'news' vazio para cada cliente

2. **Transform**
   - Instalação da biblioteca 'openai'
   - Configuração do cliente de API
   - Geração de mensagens personalizadas para cada cliente usando IA
   - Atualização do campo 'news' de cada usuário

3. **Load**
   - Gravação dos dados atualizados em 'SDW2023_atualizado.json'
   - Exibição do resultado no console

## Requisitos
- Python 3.8+
- 'pandas'
- 'openai'

## Como Usar
1. Abra 'SantanderDevWeek2023.ipynb' em Jupyter Notebook, Jupyter Lab ou VS Code.
2. Certifique-se de ter o arquivo 'SDW2023.csv' no mesmo diretório.
3. Atualize a chave de API no notebook:
   ```python
   client = OpenAI(
       api_key="YOUR_GEMINI_API_KEY",
       base_url="https://generativelanguage.googleapis.com/v1beta/"
   )
   ```
4. Execute as células do notebook na ordem:
   - Extract
   - Transform
   - Load
5. Verifique o arquivo gerado 'SDW2023_atualizado.json'.

## Observações
- O notebook usa o endpoint de chat de IA para gerar mensagens sobre a importância dos investimentos.
- Ajuste o prompt ou o modelo conforme necessário para o ambiente e o provedor de IA que estiver usando.
- Caso utilize outro endpoint ou serviço, atualize a configuração do cliente e a lógica de chamada de API.
