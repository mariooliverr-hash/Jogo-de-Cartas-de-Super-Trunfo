# 🃏 Super Trunfo de Cidades

Projeto acadêmico desenvolvido em **linguagem C** com o objetivo de simular o jogo de cartas **Super Trunfo**, utilizando dados reais de cidades brasileiras como atributos das cartas.

---

## 📋 Descrição

O programa permite que o usuário cadastre duas cartas de cidades, preenchendo atributos como população, área, PIB e pontos turísticos. Em seguida, o jogador escolhe um atributo para comparação e o programa determina qual carta vence a rodada.

---

## 🎮 Funcionalidades

- Cadastro de **duas cartas** com informações de cidades
- Cálculo automático de atributos derivados:
  - **Densidade Populacional** (hab/km²)
  - **PIB per Capita** (R$)
  - **Superpoder** (soma de todos os atributos)
- Exibição formatada dos dados de cada carta
- **Comparação entre cartas** por atributo escolhido pelo jogador
- Determinação do vencedor da rodada

---

## 🗂️ Atributos das Cartas

| Atributo | Tipo | Descrição |
|---|---|---|
| Letra do Estado | `char` | Identificador do estado |
| Código da Carta | `string` | Código único da carta |
| Nome da Cidade | `string` | Nome da cidade |
| População | `int` | Número de habitantes |
| Área da Cidade | `float` | Área em km² |
| PIB | `float` | Produto Interno Bruto em bilhões de reais |
| Pontos Turísticos | `int` | Quantidade de pontos turísticos |
| Densidade Populacional* | `float` | Calculado: População / Área |
| PIB per Capita* | `float` | Calculado: PIB / População |
| Superpoder* | `float` | Soma de todos os atributos numéricos |

*Calculado automaticamente pelo programa.*

---

## 🚀 Como Compilar e Executar

### Pré-requisitos

- Compilador C (GCC recomendado)

### Compilação

```bash
gcc -o super_trunfo super_trunfo.c
```

### Execução

```bash
./super_trunfo
```

> No Windows, utilize `super_trunfo.exe` após a compilação.

---

## 🕹️ Como Jogar

1. **Cadastre a Carta 1:** insira os dados da primeira cidade quando solicitado.
2. **Cadastre a Carta 2:** insira os dados da segunda cidade.
3. **Visualize as cartas:** o programa exibe todos os atributos de cada carta, incluindo os calculados.
4. **Escolha um atributo** para comparar entre as duas cartas:

```
1 - População
2 - Área da Cidade
3 - PIB
5 - Pontos Turísticos
6 - Densidade Populacional
7 - PIB per Capita
```

5. O programa exibe **qual carta venceu** com base no atributo escolhido.

> ⚠️ Na comparação de Densidade Populacional, **vence a carta com menor valor** (menor densidade = melhor qualidade de vida urbana).

---

## 📁 Estrutura do Projeto

```
super_trunfo/
├── super_trunfo.c   # Código-fonte principal
└── README.md        # Documentação do projeto
```

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem C**
- Biblioteca padrão `stdio.h`

---

## 👨‍🎓 Contexto Acadêmico

Projeto desenvolvido como trabalho prático universitário, com foco em:

- Declaração e uso de variáveis em C
- Entrada e saída de dados com `scanf` e `printf`
- Operadores aritméticos e relacionais
- Estruturas de controle (`switch`, `if/else`)
- Lógica de comparação entre valores

---

## 📌 Observações

- Os valores de PIB devem ser inseridos em **bilhões de reais**.
- O campo "Área" deve ser informado em **km²**.
- O código foi desenvolvido com fins educacionais e pode conter pontos de melhoria para uso em produção.