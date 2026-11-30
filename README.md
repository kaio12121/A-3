[README (1).md](https://github.com/user-attachments/files/35587766/README.1.md)
# Simulador de Carga e Performance de Servidores

Projeto A3 de **Cálculo e Álgebra Linear** · Universidade Anhembi Morumbi · 2026

Painel web em **um único arquivo HTML/JavaScript** que simula o comportamento de um servidor perto da capacidade máxima: o tempo de resposta aumenta, a memória cresce e o sistema pode travar. O simulador aplica na prática quatro conceitos da disciplina: **matrizes, limites, derivadas e primitivas**.

## Módulos

O menu lateral reúne quatro painéis. O valor de `n` alimenta os painéis **Latência da API** e **Servidores**. Os painéis **Memória RAM** e **Vazão acumulada** têm campos próprios (coeficientes e tempo).

| Painel | Conceito | Função | O que calcula |
|---|---|---|---|
| Latência da API | Limites | `T(n) = 100 / (1 − n/C)`, com `C = 1.000 req/s` | Tempo de resposta (ms). Quando `n → 1000⁻`, `T(n) → +∞` |
| Memória RAM | Derivadas | `M(t) = 2048 + 30t + 2t²` (MB) | Taxa de variação instantânea `M′(t) = 30 + 4t` (MB/s) |
| Vazão acumulada | Primitivas | `V(t) = 3t² + 4t + 10` (req/s) | Primitiva `S(t) = t³ + 2t² + 10t` e volume `S(t₁) − S(t₀)` |
| Servidores | Álgebra Linear | `carga = A · v`, com `A` matriz 3×3 | Distribuição das requisições entre S1, S2 e S3 |

### Latência da API (Limites)

- Faixas de situação: **Normal** (até 50% de `C`), **Lento** (até 90%) e **Crítico** (acima de 90%).
- Para `n ≥ 1000`, o painel mostra `+∞` e a mensagem de servidor travado.
- Inclui tabela de aproximação para `n` perto de 1.000.

### Memória RAM (Derivadas)

- Coeficientes `b₀ … b₃` editáveis, instante `t` e janela do gráfico.
- A derivada é calculada pela regra da potência: `(c·tⁿ)′ = n·c·tⁿ⁻¹`.
- Tabela do quociente `[M(t+h) − M(t)] / h` para `h → 0` e reta tangente no gráfico.
- Capacidade de RAM assumida: 8.192 MB.

### Vazão acumulada (Primitivas)

- Coeficientes `a₀ … a₃` editáveis e intervalo `[t₀, t₁]`.
- Primitiva pela regra `∫ c·tⁿ dt = c/(n+1)·tⁿ⁺¹`, com `C = 0` (a constante se cancela em `S(t₁) − S(t₀)`).
- O volume acumulado é a área sob a curva `V(t)`.

### Servidores (Álgebra Linear)

Matriz de distribuição `A` (linhas = servidores, colunas = tipos de tarefa):

```
[ 0.5  0.2  0.3 ]
[ 0.3  0.5  0.2 ]
[ 0.2  0.3  0.5 ]
```

- Vetor de requisições: `v = (0,5N; 0,3N; 0,2N)`.
- Cada coluna de `A` soma 1, então a soma das cargas é sempre igual ao total de requisições (o painel faz essa verificação).
- Capacidade de 500 req/s por servidor. O limite de 1.000 req/s da API é um gargalo independente.

## Exemplos para testar

| Entrada | Resultado esperado |
|---|---|
| `n = 500` | Latência 200 ms; cargas (185; 170; 145), ou seja, 37%, 34% e 29% |
| `n = 900` | Latência 1.000 ms (Lento) |
| `n = 1000` | Latência `+∞`, alerta de limite da API |
| RAM, `t = 5` | `M = 2.248 MB` e `M′ = 50 MB/s` |
| Vazão, de 0 a 4 s | `S(4) − S(0) = 136` requisições |
| Campo vazio, texto ou número negativo | Mensagem de aviso, sem quebrar o programa |

## Estrutura do código

O arquivo `index.html` contém HTML, CSS e JavaScript. As funções principais ficam expostas em `window.SimuladorServidores`:

| Função | Papel |
|---|---|
| `T(n)` | Tempo de resposta da API |
| `derivada(coef)` | Derivada de um polinômio (regra da potência) |
| `avaliarPolinomio(coef, t)` | Valor do polinômio em `t` |
| `primitiva(coef)` | Primitiva de um polinômio (com `C = 0`) |
| `volumeAcumulado(coef, t0, t1)` | `S(t₁) − S(t₀)` |
| `calcularCarga(total)` | Multiplicação matriz × vetor e verificação da soma |

## Tecnologias

HTML5, CSS3 e JavaScript (sem bibliotecas externas). Gráficos desenhados com `<canvas>`. Editor: VS Code. Versionamento: Git e GitHub.

## Equipe

| Integrante | Responsabilidade |
|---|---|
| Josué Sukami Pedro Mbele | Interface e layout (HTML/CSS) |
| Theodoro Leoni Tenreiro | Módulo de matrizes |
| Kaio Silva Oliveira | Módulo de limites |
| Bernardo Candelaria Corvino Iaconis | Módulo de derivadas; apresentação, testes finais e GitHub |
| Victoria Gonçalves Gambarini | Módulo de primitivas |
| Luna AbouLatif | Relatório técnico |

**Professores:** João Gabriel Abreu Bejarano e Husani Kamau Poli dos Santos.
