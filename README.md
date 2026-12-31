<div align="center">

# 🧠 codewars — Lógica & Algoritmos em Python

**Repositório de prática contínua em lógica de programação, algoritmos e resolução de problemas do Codewars e do Beecrowd em Python puro (zero dependências externas).**

[![Python 3](https://img.shields.io/badge/Python_3-Stdlib_Pura-3776AB?style=for-the-badge&logo=python&logoColor=white)](#-catálogo-de-soluções)
[![Codewars 6 Katas](https://img.shields.io/badge/Codewars-6_Katas-B1361E?style=for-the-badge&logo=codewars&logoColor=white)](#-codewars-funções-puras)
[![Beecrowd 2 Problemas](https://img.shields.io/badge/Beecrowd-2_Problemas-F7931E?style=for-the-badge)](#-beecrowd-entradasaída-padrão)
[![Zero Dependências](https://img.shields.io/badge/Depend%C3%AAncias-Zero-2ea043?style=for-the-badge)](#-como-executar-localmente)
[![Licença MIT](https://img.shields.io/github/license/Guilherme-Kaua/codewars?style=for-the-badge&label=Licen%C3%A7a&color=6e7681)](LICENSE)

<br />

[📊 Painel Ao Vivo](#-painel-ao-vivo-do-projeto) ·
[🔄 Organização](#-organização-dos-estudos) ·
[📚 Catálogo de Soluções](#-catálogo-de-soluções) ·
[🧱 Estrutura](#-estrutura-do-repositório) ·
[🚀 Como Executar](#-como-executar-localmente)

</div>

---

## 📊 Painel Ao Vivo do Projeto

> 🔄 **Autoatualização contínua (zero manutenção manual):** os indicadores abaixo consultam diretamente os metadados públicos do **GitHub**, refletindo automaticamente novas soluções e commits adicionados ao repositório.

| Dimensão | Indicadores em Tempo Real |
| :--- | :--- |
| **🚀 Atividade** | [![Último Commit](https://img.shields.io/github/last-commit/Guilherme-Kaua/codewars?label=%C3%BAltimo%20commit&color=1f6feb)](https://github.com/Guilherme-Kaua/codewars/commits/main) [![Atividade](https://img.shields.io/github/commit-activity/m/Guilherme-Kaua/codewars?label=commits&color=8957e5)](https://github.com/Guilherme-Kaua/codewars/graphs/commit-activity) |
| **🧱 Código & Distribuição** | [![Linguagem Principal](https://img.shields.io/github/languages/top/Guilherme-Kaua/codewars?color=3776AB)](https://github.com/Guilherme-Kaua/codewars) [![Tamanho do Código](https://img.shields.io/github/languages/code-size/Guilherme-Kaua/codewars?label=c%C3%B3digo&color=2ea043)](https://github.com/Guilherme-Kaua/codewars) [![Licença](https://img.shields.io/github/license/Guilherme-Kaua/codewars?label=licen%C3%A7a&color=6e7681)](LICENSE) |

---

## 🔄 Organização dos Estudos

```mermaid
flowchart LR
    CW["🥋 Codewars<br/>Funções puras e katas por nível (kyu)"] --> MATH["🧮 Matemática & Dígitos<br/>Múltiplos, intervalos e raiz digital"]
    CW --> LOGIC["🔀 Condicionais & Strings<br/>Plano cartesiano, pluralização e debug"]
    BC["🐝 Beecrowd<br/>Leitura stdin e formatação estrita stdout"] --> IO["⌨️ Entrada/Saída & Precisão<br/>Parsing com split() e casas decimais"]
    MATH --> PY["🐍 Python 3 Puro<br/>Sem bibliotecas externas"]
    LOGIC --> PY
    IO --> PY
```

---

## 📚 Catálogo de Soluções

### 🥋 Codewars (Funções Puras)

| Desafio | Nível | Função Principal | Conceitos Praticados | Arquivo |
| :--- | :---: | :--- | :--- | :--- |
| **Multiples of 3 or 5** | `6 kyu` | `solution(n)` | Soma de múltiplos com filtro modular (`% 3`, `% 5`) e guarda para `n <= 0` | [Multiples of 3 or 5.py](Multiples%20of%203%20or%205.py) |
| **Sum of Digits / Digital Root** | `6 kyu` | `digital_root(n)` | Redução iterativa da soma dos algarismos até restar um único dígito | [Digital Root.py](Sum%20of%20Digits/Digital%20Root.py) |
| **Who likes it?** | `6 kyu` | `likes(names)` | Formatação condicional de strings conforme cardinalidade da lista (`0` a `N` itens) | [Who likes it.py](Who%20likes%20it.py) |
| **Beginner Series #3 Sum of Numbers** | `7 kyu` | `get_sum(a, b)` | Soma inclusiva de todos os inteiros em um intervalo ordenado entre `a` e `b` | [Sum of Numbers.py](Sum%20of%20Numbers.py) |
| **Quadrants** | `8 kyu` | `quadrant(x, y)` | Classificação de coordenadas `(x, y)` nos 4 quadrantes do plano cartesiano | [quadrants.py](quadrants.py) |
| **Grasshopper - Debug** | `8 kyu` | `weather_info(temp)` | Refatoração e depuração da conversão Fahrenheit → Celsius | [Grasshopper - Debug.py](Grasshopper%20-%20Debug.py) |

### 🐝 Beecrowd (Entrada/Saída Padrão)

| Problema | Conceitos Praticados | Arquivo |
| :--- | :--- | :--- |
| **1005 — Média 1** | Média ponderada (pesos `3.5` e `7.5`) e saída formatada com 5 casas decimais (`MEDIA = X.XXXXX`) | [Media 1.py](BeeCrowd/Media%201.py) |
| **1010 — Cálculo Simples** | Parsing de linhas `stdin` com `split()` e saída monetária formatada (`VALOR A PAGAR: R$ X.XX`) | [calculoSimples.py](BeeCrowd/calculoSimples.py) |

---

## 🧱 Estrutura do Repositório

```text
codewars/
├── BeeCrowd/
│   ├── Media 1.py               # Beecrowd 1005 — Média ponderada
│   └── calculoSimples.py        # Beecrowd 1010 — Cálculo simples de peças
├── Sum of Digits/
│   └── Digital Root.py          # Codewars 6 kyu — Raiz digital iterativa
├── Grasshopper - Debug.py       # Codewars 8 kyu — Conversão Fahrenheit → Celsius
├── Multiples of 3 or 5.py       # Codewars 6 kyu — Soma de múltiplos de 3 ou 5
├── Sum of Numbers.py            # Codewars 7 kyu — Soma inclusiva de intervalo
├── Who likes it.py              # Codewars 6 kyu — Formatação dinâmica de curtidas
├── quadrants.py                 # Codewars 8 kyu — Identificação de quadrantes
└── LICENSE                      # Licença MIT
```

---

## 🚀 Como Executar Localmente

Requer apenas **Python 3** instalado (nenhuma dependência externa):

```bash
# Executar um script com saída direta
python "Sum of Numbers.py"

# Testar uma função pura diretamente via linha de comando
python -c "import quadrants; print(quadrants.quadrant(-2, 5))"

# Executar um problema do Beecrowd informando a entrada padrão
python "BeeCrowd/Media 1.py"
```

---

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](LICENSE) para mais detalhes.
