# Plataformas e Sistemas de Alto Desempenho

Práticas da disciplina Plataformas e Sistemas de Alto Desempenho, do curso de Engenharia da Computação da Universidade Veiga de Almeida (UVA).

Autor: João Pedro Bandeira dos Santos

## Requisitos

- Python 3.9 ou superior
- Apenas a biblioteca padrão; não é preciso `pip install`
- Execução local em `127.0.0.1`, sem internet nem servidor externo

No Windows, use `py` no lugar de `python` se o comando não for encontrado.

## Prática 1: processos e sockets TCP

Arquivo: [`pratica1_tcp_processos.py`](pratica1_tcp_processos.py)

Um coordenador TCP guarda o estoque de um produto e sua versão. Três processos (A, B e C) enviam heartbeats, recebem a versão mais recente do estoque e mostram a detecção de falha por timeout e a recuperação de um nó.

```bash
python pratica1_tcp_processos.py
```

Saída esperada: estoque 10 (v0), alteração para 7 (v1), nó B marcado como `SEM CONTATO`, alteração para 5 (v2) e B recuperando a versão 2 ao reiniciar.

## Prática 2: comunicação e sincronização

Arquivo: [`pratica2_comunicacao_sincronizacao.py`](pratica2_comunicacao_sincronizacao.py)

Demonstra RPC com serviço de nomeação, barreira de sincronização, relógios lógicos de Lamport e vetoriais, eleição pelo algoritmo Bully e votação por quórum de maioria.

```bash
python pratica2_comunicacao_sincronizacao.py                 # todas as demonstrações
python pratica2_comunicacao_sincronizacao.py --modo rpc
python pratica2_comunicacao_sincronizacao.py --modo relogios
python pratica2_comunicacao_sincronizacao.py --modo eleicao
python pratica2_comunicacao_sincronizacao.py --modo maioria
```

RPC e barreira usam comunicação real entre processos locais. Relógios, eleição e quórum são simulações em memória.

## Observações

São laboratórios didáticos. Portas, PIDs e horários mudam a cada execução. Os programas não implementam consenso completo (como Raft) nem tolerância à falha do coordenador.
