# calibrador_regress-o_linear_python

# 📊 ESP32 Metrology Calibration & Crosstalk Analysis

Este repositório contém o script de pós-processamento estatístico e metrológico utilizado para a validação e calibração da **Fase 2 ($V_2$)** de um medidor inteligente de grandezas elétricas baseado no microcontrolador ESP32.

O script automatiza o cálculo do valor eficaz (True RMS) a partir de bancos de dados locais SQLite, processa arquivos de referência de um osciloscópio digital Tektronix, calcula o erro percentual absoluto e aplica o **Método dos Mínimos Quadrados (MMQ)** para gerar os coeficientes de calibração definitivos para o firmware do dispositivo. Adicionalmente, o programa realiza o mapeamento estatístico do ruído de fundo (*crosstalk*) induzido nos canais adjacentes desenergizados ($V_1$ e $V_3$).

---

## ⚡ Funcionalidades

* **Extração Atômica por Período:** Agrupa as amostras instantâneas gravadas no SQLite (`ondas_trifasicas`) por `timestamp` único para isolar e calcular o True RMS estrito de ciclos senoidais de exatamente 100 pontos (60 Hz).
* **Parser de Referência Metrológica:** Lê e processa os dados de alta resolução temporal exportados em arquivos `.CSV` pelo osciloscópio Tektronix TBS1052C, ignorando metadados de cabeçalho automaticamente.
* **Regressão Linear Automatizada:** Executa o ajuste linear polinomial de primeiro grau ($y = ax + b$) para extrair os fatores de correção de ganho ($a$) e *offset* ($b$) necessários para o driver do ADC.
* **Mapeamento de Diafonia (Crosstalk):** Analisa quantitativamente a amplitude de tensão espúria induzida nos canais flutuantes/desconectados devido ao acoplamento capacitivo parasitário da placa de circuito impresso.
* **Visualização Científica para TCC:** Gera relatórios tabulados formatados no terminal e exporta gráficos em alta resolução (300 DPI) prontos para inclusão em documentos LaTeX.

---

## 📂 Estrutura de Arquivos de Entrada

Para que o script execute corretamente, os arquivos gerados nos ensaios de bancada devem estar localizados no mesmo diretório do script, nomeados da seguinte forma:

```bash
├── calibracao.py
├── bancada_amostras127.db  # Banco SQLite do degrau de 127V
├── bancada_amostras160.db  # Banco SQLite do degrau de 160V
├── bancada_amostras180.db  # Banco SQLite do degrau de 180V
├── bancada_amostras200.db  # Banco SQLite do degrau de 200V
├── bancada_amostras220.db  # Banco SQLite do degrau de 220V
├── TEK00000.CSV            # Captura do canal padrão (127V)
├── TEK00001.CSV            # Captura do canal padrão (160V)
└── TEK00002.CSV            # Captura do canal padrão (180V)

```

---

## 🛠️ Pré-requisitos e Instalação

O script foi desenvolvido sobre o ecossistema Python 3 e utiliza bibliotecas consagradas de análise de dados e computação científica.

1. Clone o repositório para sua máquina local:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio

```

2. Instale as dependências necessárias utilizando o gerenciador de pacotes `pip`:

```bash
pip install numpy pandas matplotlib tabulate

```

---

## 🚀 Como Executar

Com os bancos de dados `.db` e arquivos `.CSV` devidamente posicionados na raiz do diretório, execute o script principal através do terminal:

```bash
python calibracao.py

```

### 🖥️ Saída do Terminal

O programa imprimirá uma tabela detalhada comparando o comportamento do protótipo antes e depois da calibração, acompanhada da linha de código final correspondente à **Equação de Produção Metrológica** calculada para inserção nas macros do seu firmware:

```text
==============================================================================================================
📊 METROLOGIA DA FASE 2 E MAPEAMENTO DE INTERFERÊNCIA RESIDUAL (RUÍDO)
==============================================================================================================
+-----------+----------------+--------------+---------------+------------------+---------------+--------------+--------------+
| Nominal   | Osciloscópio   | V2 (Antes)   | Erro V2 (An)  | V2 (Calibrado)   | Erro V2 (Ap)  | V1 (Ruído)   | V3 (Ruído)   |
+===========+================+==============+===============+==================+===============+==============+==============+
| 127V      | 127.82 V       | 158.06 V     | 23.66 %       | 128.26 V         | 0.34 %        | 30.76 V      | 30.55 V      |
+-----------+----------------+--------------+---------------+------------------+---------------+--------------+--------------+
| 160V      | 160.63 V       | 199.18 V     | 24.00 %       | 160.52 V         | 0.07 %        | 39.09 V      | 38.81 V      |
+-----------+----------------+--------------+---------------+------------------+---------------+--------------+--------------+
...
🎯 Equação de Produção para o ESP32: V2_real = (0.784516 * V2_medido) + (4.258700)

```

---

## 📈 Artefatos Gerados

Após a conclusão dos cálculos, o script exportará automaticamente dois arquivos gráficos fundamentais para a validação do hardware perante a banca examinadora:

1. **`curva_regressao_v2.png`**: Gráfico contendo os pontos de dispersão empíricos e a reta de ajuste obtida por regressão linear, demonstrando a linearidade do circuito.
2. **`analise_de_ruido_canais.png`**: Gráfico comparativo que comprova cientificamente o comportamento do canal ativo contra o surgimento proporcional de tensões espúrias induzidas nos canais desenergizados por acoplamento de alta impedância (*crosstalk*).

---

## 📝 Licença

Este projeto está sob a licença MIT. Sinta-se livre para utilizá-lo e adaptá-lo para pesquisas e trabalhos acadêmicos de engenharia de instrumentação e sistemas embarcados.