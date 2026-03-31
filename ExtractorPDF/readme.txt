🔹 Objetivo

Este workflow automatiza o processo de captura e organização de dados de currículos ou outros documentos PDF enviados para uma pasta específica no Google Drive.

Ele permite:

Receber PDFs automaticamente.
Extrair campos como Nome, Email, Cursos e Contato.
Inserir os dados extraídos em uma planilha do Google Sheets.

Perfeito para processos de RH, captação de leads ou controle de documentos.

🔹 Como funciona

O workflow tem os seguintes passos:

Google Drive Trigger
Observa uma pasta específica no Google Drive.
Dispara o workflow quando um novo arquivo PDF é criado.
Download file
Baixa o arquivo PDF do Google Drive para processamento.
Extract from File
Extrai o conteúdo textual do PDF para ser processado pelo próximo nó.
OpenAI Chat Model
Usa o modelo gpt-5-mini para auxiliar na extração inteligente de informações estruturadas.
Information Extractor
Extrai os seguintes campos do texto:
NOME
EMAIL
CURSOS
CONTATO
Append row in sheet
Insere os dados extraídos em uma planilha do Google Sheets, mantendo um registro atualizado.
🔹 Tecnologias usadas
n8n – Orquestração e automação de workflow.
Google Drive – Armazenamento dos PDFs.
Google Sheets – Armazenamento final dos dados.
OpenAI GPT-5 mini – Processamento de linguagem e extração de dados estruturados.
🔹 Configuração

Para usar o workflow:

Configurar credenciais:
Google Drive OAuth2
Google Sheets OAuth2
OpenAI API Key (opcional: Hugging Face API se preferir outro modelo)
Definir a pasta do Google Drive a ser monitorada.
Definir a planilha Google Sheets de destino.
Ativar o workflow.

⚠️ Importante:
Não inclua tokens ou credenciais no GitHub. Use variáveis de ambiente ou o sistema de credenciais do n8n.

🔹 Resultado

Exemplo de linha na planilha:

NOME	EMAIL	CURSOS	CONTATO
Felipe Yan Franca	felipeyan.salsicha@gmail.com
	HTML e CSS; UIPath (Automação Robótica de Processos - RPA); JavaScript; Excel; Automação com n8n; SDR / Comercial	61994382871
🔹 Benefícios
Automatiza processos repetitivos.
Reduz erros de digitação e organização manual.
Integra facilmente sistemas de armazenamento, planilhas e IA.
Pode ser adaptado para diferentes tipos de documentos ou dados.