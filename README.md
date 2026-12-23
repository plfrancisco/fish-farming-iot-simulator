# Simulador IoT de Piscicultura

Gera leituras realistas de sensores de tanques de peixes e as grava em um banco PostgreSQL na nuvem.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## Sobre

O script simula o monitoramento de tanques de piscicultura. A cada execução, lê os tanques cadastrados no banco, gera uma leitura para cada um conforme o horário atual e insere tudo de uma vez com `executemany`.

- **Dados realistas:** a temperatura segue um ciclo diário (senoide), e pH e oxigênio variam de forma correlacionada, com ruído estatístico.
- **Eventos críticos:** uma lógica probabilística gera crises de oxigênio, úteis para testar análises de risco.
- **Banco na nuvem:** conexão com o PostgreSQL (Neon) via Psycopg2, com tratamento de exceções e controle de transação (commit/rollback).

## Tecnologias

Python 3.11, NumPy, Faker, Psycopg2 e PostgreSQL (Neon).

## Como executar

Pré-requisitos: Python 3.11 e um banco PostgreSQL com as tabelas `tanques` e `leituras_iot`.

```bash
git clone https://github.com/plfrancisco/fish-farming-iot-simulator.git
cd fish-farming-iot-simulator
pip install -r requirements.txt
export DB_URL_NEON="postgresql://usuario:senha@host/banco"
python main.py
```

A string de conexão fica na variável de ambiente `DB_URL_NEON`, nunca no código.

## Estrutura do projeto

```text
.
├── main.py            # geração das leituras e gravação no banco
├── requirements.txt   # dependências
└── runtime.txt        # versão do Python
```

## Autor

[Pedro Lucas Francisco](https://github.com/plfrancisco)
