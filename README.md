# CyberRAG

Assistente inteligente para consulta de documentação de
Cybersecurity utilizando Retrieval-Augmented Generation (RAG).

## Objetivo

Desenvolver uma aplicação capaz de recuperar informações
de documentos técnicos de segurança e gerar respostas
contextualizadas utilizando um modelo de linguagem.

## Tecnologias

- Python
- Google Colab
- HuggingFace Transformers
- Sentence Transformers
- FAISS
- PyTorch

## Arquitetura

1. Recebimento de uma pergunta.
2. Geração de embedding da pergunta.
3. Recuperação dos documentos relevantes utilizando FAISS.
4. Envio do contexto recuperado ao LLM.
5. Geração de uma resposta contextualizada.

## Modelo utilizado

- Embeddings: paraphrase-multilingual-MiniLM-L12-v2
- LLM: Qwen2.5-0.5B-Instruct

## Resultados

Foram realizados testes envolvendo consultas sobre
Brute Force, Phishing e informações ausentes na base.

A aplicação conseguiu recuperar documentos relevantes
e gerar respostas contextualizadas nos experimentos.

## Limitações

- Base de conhecimento pequena e estática.
- Recuperação limitada aos três documentos mais relevantes.
- Possibilidade de alucinações do modelo.
- Ausência de atualização automática dos documentos.

## Como executar

1. Abra o arquivo CyberRAG.ipynb no Google Colab.
2. Execute as células sequencialmente.
3. Aguarde o carregamento dos modelos.
4. Realize suas próprias consultas.

## Colaboradores

Murillo Henrico Wagner Gonçalves
Leonardo Ignacio Esteves Freire Pimentel
Alisson Souza Ribeiro
Giovanni Pascuotte

Projeto acadêmico desenvolvido para demonstrar
a aplicação de Retrieval-Augmented Generation em Python.
