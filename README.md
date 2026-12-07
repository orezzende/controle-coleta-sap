# Controle de Coleta · Conferência de Segregados

Ferramenta web para conferir a coleta de segregados farmacêuticos bipando as etiquetas e comparando com a base extraída do SAP. Roda direto no navegador, sem servidor.

**Demonstração:** https://orezzende.github.io/controle-coleta-sap/

## O que faz
- Carrega a base do SAP (aba **BANCO ID**, em `.xlsx`, `.xlsm` ou `.csv`) e os **conferentes** (aba CONFERENTES ou cadastro manual)
- Conferência por etiqueta: bipa, informa os volumes e grava
- Andamento da coleta em tempo real (percentual de etiquetas conferidas)
- Apuração de **sobra** e **falta**, com opção de ocultar até a exportação
- Lista de etiquetas não cadastradas na base
- Desfazer e editar gravações
- Salvamento automático no navegador, backup em `.json` e opção de pasta para atualizar o Excel a cada gravação

## Tecnologias
HTML, CSS, JavaScript, SheetJS e JSZip.

## Como usar
Abra o `index.html` no navegador ou acesse a demonstração e carregue uma base do SAP em "Base e salvamento".

## Autor
Daniel Rezende · [GitHub](https://github.com/orezzende)
