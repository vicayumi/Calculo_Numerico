<div align="center">

# Cálculo Numérico

**Atividades em Python com simulações, gráficos e exercícios resolvidos**

Erros numéricos · Raízes de equações · Sistemas lineares · Interpolação

[![Python 3](https://img.shields.io/badge/Python-3-306998?style=flat-square&logo=python&logoColor=white)](#como-executar)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white)](#atividades)
[![Google Colab](https://img.shields.io/badge/Google_Colab-Executar-F9AB00?style=flat-square&logo=googlecolab&logoColor=black)](#como-executar)

[Atividades](#atividades) · [Como executar](#como-executar) · [Materiais de apoio](#materiais-de-apoio)

</div>

## Atividades

Os notebooks combinam explicações, código e resultados para explorar como a precisão, a escolha do método e os dados de entrada afetam as soluções.

| Notebook | O que você encontra | Executar |
| :--- | :--- | :---: |
| [Atividade 1](Atividade1_CN.ipynb) | **Erros numéricos.** Truncamento, arredondamento e propagação de erros no cálculo da vazão de um nanocateter. | [Colab][colab-1] |
| [Atividade 2](Atividade2_CN.ipynb) | **Estabilidade e overflow.** Simulação de escoamento entre placas com Euler explícito e diferenças finitas centrais. | [Colab][colab-2] |
| [Atividade 3](Atividade3_CN.ipynb) | **Raízes de funções.** Comparação entre bisseção, Newton–Raphson e secante, com animações das iterações. | [Colab][colab-3] |
| [Atividade 4](Atividade4_CN.ipynb) | **Eliminação de Gauss.** Resolução de um sistema linear com três incógnitas, com animação das operações nas linhas da matriz e dos planos no espaço. | [Colab][colab-4] |
| [Atividade 5](Atividade5_CN.ipynb) | **Sistemas lineares.** Eliminação de Gauss sem pivoteamento, com resolução manual e aplicação a um balanço térmico. | [Colab][colab-5] |
| [Atividade 6](Atividade6_CN.ipynb) | **Método de Gauss–Seidel.** Solução iterativa de um sistema linear e acompanhamento do erro entre iterações. | [Colab][colab-6] |
| [Atividade 7](Atividade7_CN.ipynb) | **Interpolação polinomial.** Estimativas entre pontos medidos, extrapolação e efeito do grau do polinômio. | [Colab][colab-7] |
| [Atividade 8](Atividade8_CN.ipynb) | **Erros de interpolação.** Reconstrução da temperatura de uma barra aquecida com Lagrange e splines, variando a posição dos sensores e o ruído das medições. | [Colab][colab-8] |

## Como executar

### No Google Colab

1. Clique em **Colab** na linha da atividade.
2. No menu **Ambiente de execução**, selecione **Executar tudo**. Para acompanhar o raciocínio e os resultados, execute uma célula por vez.

### No seu computador

Com o Git e o Python 3 instalados, execute estes comandos e abra o notebook desejado no JupyterLab.

```bash
git clone https://github.com/vicayumi/Calculo_Numerico.git
cd Calculo_Numerico
python -m pip install jupyterlab numpy pandas matplotlib scipy pillow
python -m jupyterlab
```

Use o Colab para executar a etapa de download dos GIFs e da tabela de resultados da Atividade 3. Essa etapa usa `google.colab.files`.

## Complemento das Atividades 3 e 6

- [Atividade 6 em PDF](Atividade6_CNpdf.pdf)
- [Arquivo do Mathcha](Atividade3-Matcha_CN)

## Atividade das Funções em Python e a Literatura Matemática
- [Funções em Python (PDF)](Fun%C3%A7%C3%B5es%20em%20Python.pdf)
- [Minha Literatura Matemática (PDF)](Minha%20Literatura%20Matem%C3%A1tica.pdf)

[colab-1]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade1_CN.ipynb
[colab-2]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade2_CN.ipynb
[colab-3]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade3_CN.ipynb
[colab-4]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade4_CN.ipynb
[colab-5]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade5_CN.ipynb
[colab-6]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade6_CN.ipynb
[colab-7]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade7_CN.ipynb
[colab-8]: https://colab.research.google.com/github/vicayumi/Calculo_Numerico/blob/main/Atividade8_CN.ipynb
