# Classificador de Chamados — Demo Google AI Studio

Este repositório contém o material de apoio para a live **"Gemini para Desenvolvedores: Como Construir um Agente de IA com Google AI Studio"**.

## O que tem aqui

- `prompt.txt` — o prompt completo usado no Google AI Studio (Build Mode) para gerar o app de classificação de chamados
- `chamados_suporte.csv` — planilha de exemplo com 10 chamados de suporte, prontos para importar no Google Sheets (sobe separadamente)

## Sobre o projeto

A ideia é mostrar a diferença entre **usar IA para responder perguntas** (como o Gemini dentro do Google Sheets já faz) e **construir uma ferramenta que age sozinha** — um agente que lê uma fila de chamados, classifica prioridade, gera respostas e sinaliza quando precisa de um humano.

> O Gemini no Sheets responde perguntas para você. O AI Studio constrói a ferramenta que responde perguntas para os outros.

## Como usar

### 1. Suba a planilha
Crie uma planilha no Google Sheets, renomeie a aba para `Chamados_Suporte` e importe o conteúdo de `chamados_suporte.csv`. Mantenha a planilha na raiz do seu Google Drive — não dentro de subpastas, para facilitar a localização durante a conexão.

### 2. Use o prompt no AI Studio
Acesse [aistudio.google.com](https://aistudio.google.com), entre no **Build Mode** e cole o conteúdo de `prompt.txt`. O Gemini vai gerar o app completo: frontend, lógica de classificação e interface dos cards.

### 3. Teste sem precisar de login
O app já abre com dados de exemplo simulados. Você pode testar a classificação, editar respostas e aprovar chamados sem precisar conectar nenhuma conta antes. A conexão com a planilha real do Google Sheets é opcional e aparece como um botão separado.

### 4. Publique
Você pode publicar direto pelo AI Studio (Starter Tier) ou exportar o código (botão **Get code**) e hospedar onde preferir, por exemplo, no [Vercel](https://vercel.com), conectando o repositório do GitHub e configurando sua chave da API do Gemini como variável de ambiente.

## Aviso sobre uso gratuito

Este projeto foi construído inteiramente com recursos gratuitos do Google AI Studio (modelo Gemini Flash). A camada gratuita tem limites de uso diário e os dados processados podem ser usados pelo Google para melhorar seus modelos. Não recomendado para dados reais de clientes sem revisar a política de privacidade do tier pago.
